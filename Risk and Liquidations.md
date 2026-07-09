# Risk and Liquidations

How XOXNO Lending decides an account is solvent, what gates new borrowing, how spokes change those gates, and how liquidation and bad-debt socialization work.

All risk math computes in USD WAD. Prices come from the controller's oracle layer, which resolves every priced read through one strict, fail-closed path — there is no separate "liquidation" or "risk-increasing" leniency tier. See [[Oracle System]] for price resolution and [[Accounting and Numeric Domains]] for the numeric model and rounding directions.

## Health factor

The health factor (HF) is liquidation-threshold-weighted collateral divided by total borrow value, in WAD ([`contracts/controller/src/risk/totals.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/risk/totals.rs)):

```text
weighted_collateral = sum(collateral_value * liquidation_threshold_bps / BPS)
total_borrow        = sum(borrow_value)
HF                  = weighted_collateral / total_borrow
```

- `HF >= 1.0 WAD` with debt present: the account is solvent.
- `HF < 1.0 WAD` with debt present: the account is liquidatable.
- No debt: `HF = i128::MAX`, treated as infinite.
- A tiny debt against large collateral can produce a ratio too large for `i128`. The division saturates to `i128::MAX` instead of reverting, so a legitimately over-collateralized account never hard-fails a health check on the size of its own debt.

The HF uses liquidation thresholds, not LTV. Collateral value is floored at each step, the threshold weighting is floored, and the final division floors, so rounding slack cannot push a failing account above the `1.0` boundary.

## LTV and liquidation threshold

Two per-asset risk parameters gate two distinct events:

- Loan-to-value (LTV) gates new borrowing. New debt is admitted only while:

  ```text
  post_borrow_total_debt <= sum(collateral_value * loan_to_value_bps / BPS)
  ```

  `require_post_pool_risk_gates` checks this LTV bound and the HF bound together, in one prefetch, after the pool call that opens the debt. Both fail with `InsufficientCollateral`; a configured minimum floor beneath that fails with `MinBorrowCollateralNotMet`.

- Liquidation threshold gates liquidation, through the HF above.

Configuration requires `liquidation_threshold_bps > loan_to_value_bps`, so an account that borrows to its LTV limit still sits above the liquidation boundary. The gap between LTV and threshold is the safety buffer. Using the liquidation threshold for borrow admission would admit too much debt.

Separately, the pool itself rejects a borrow whose raw amount rounds down to zero scaled debt shares under the current borrow index (`BorrowRoundsToZeroShares`). Without this guard a vanishingly small borrow could debit pool cash and transfer tokens while recording no debt at all — a free borrow. The protocol's own decimal and index bounds already keep any real 1-unit borrow positive by a thin margin; the guard is defense in depth against that margin narrowing.

Other config bounds enforced at listing ([`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md), §4.1):

| Constraint | Meaning |
|---|---|
| `liquidation_threshold_bps <= BPS` | Threshold cannot exceed 100% |
| `liquidation_threshold_bps * (BPS + liquidation_bonus_bps) <= BPS * BPS` | Seizure ceiling: `threshold * (1 + bonus)` stays `<= 100%` |
| `liquidation_fees_bps <= BPS` | Protocol fee on the bonus cannot exceed 100% |
| `MinBorrowCollateralUsd` | Minimum LTV-weighted collateral required while debt exists (non-negative, `0` disables the floor) |

The seizure ceiling is a per-asset bound, not a flat maximum bonus. The product `threshold * (1 + bonus)` must stay at or below 100%, so a liquidation cannot be configured to seize more than the position holds.

## Spokes: scoped risk parameters

A **spoke** is a named, independently configured view over the shared central pool: its own per-asset LTV, liquidation threshold, bonus, protocol fee, supply/borrow caps, pause/freeze flags, optional oracle override, and liquidation curve (below). An account belongs to exactly one spoke (`AccountMeta.spoke_id`), and every risk parameter used to price its positions comes from that spoke's listing of the asset, not from a single global market config ([`contracts/controller/src/spoke/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/contracts/controller/src/spoke), [`contracts/controller/src/config/spoke.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/config/spoke.rs)).

This is the successor to what earlier versions of the protocol called e-mode: instead of a single opt-in category that boosts LTV for correlated assets, every account already sits in a spoke, and any spoke can list an asset with tighter or looser risk parameters than another. A "high-LTV stablecoin" grouping is a spoke that lists only stablecoins with a higher LTV; a conservative spoke can list volatile assets with a lower one.

- `governance.propose_add_spoke` → `create_hub` / `add_spoke` create a hub (an isolated-liquidity domain gating which `(hub, asset)` markets exist) and a spoke within it. `add_spoke` stamps the spoke with default liquidation-curve values so storage always carries effective parameters.
- `add_asset_to_spoke` / `edit_asset_in_spoke` (input: `SpokeAssetArgs`) list or update an asset's `SpokeAssetConfig` for one spoke: `is_collateralizable`, `is_borrowable`, `paused`, `frozen`, `loan_to_value`, `liquidation_threshold`, `liquidation_bonus`, `liquidation_fees`, `supply_cap`, `borrow_cap`, and an optional per-spoke `oracle_override`. `paused` blocks every action (supply, borrow, withdraw, repay) on that spoke-asset; `frozen` blocks new entries only, so existing positions can still exit.
- `remove_asset_from_spoke` delists one asset from one spoke. `remove_spoke` deprecates the whole spoke (`SpokeConfig.is_deprecated`): new activity is blocked (`SpokeDeprecated`), but existing positions in that spoke keep pricing and can still be closed.

Every governance-scheduled spoke edit re-validates `liquidation_threshold_bps > loan_to_value_bps` and the seizure ceiling at execute time, not just at propose time, so a stale or bypassed proposal can't slip an unsafe config into storage.

## Liquidation flow

`liquidate(liquidator, account_id, debt_payments)` is open to any liquidator beyond authorizing their own debt spend ([`contracts/controller/src/positions/liquidation/mod.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/mod.rs)). The pipeline runs auth, aggregate, cache, validate, plan, repay, seize, post-check, persist, emit.

1. Authorization and guards. The call requires `liquidator.require_auth()` and reverts if a flash loan is in progress. The liquidator cannot be the account owner.
2. Pricing. Every price read goes through the protocol's one fail-closed resolution path: a missing, stale, or unreadable source reverts, and a price outside the tolerance band reverts with `UnsafePriceNotAllowed`. There is no permissive fallback for liquidation or for any other priced flow — permissiveness only exists as a flow choosing not to price at all (`repay` never needs a price to reduce debt).
3. HF gate. A debt-free account reverts immediately with `HealthFactorTooHigh`, skipping pricing entirely. Otherwise liquidation proceeds only when `HF < 1.0 WAD`; an account at or above `1.0` reverts the same way.
4. Plan repayment. The liquidator's aggregated payments are capped at each position's actual debt (computed with a ceiling close-amount), and any excess is refunded. Seizure math uses the normalized `repay_usd`, not the raw payment.
5. Repay and seize. Repaid debt transfers from the liquidator into the central pool and settles in one batched pool call, which burns the matching scaled debt. Collateral seizes to the liquidator in one batched pool call, with bonus; the protocol fee on the bonus is credited to the pool's protocol-revenue accrual.
6. Post-check. The controller re-aggregates totals. If the account is now socializable bad debt it runs cleanup; otherwise it persists both account sides.

Liquidation deliberately bypasses the spoke's `paused` flag — pausing an asset for an incident must not also block the liquidations that keep the market solvent. Ordinary `withdraw` and `repay` honor `paused` (a `frozen` asset still allows both).

### Liquidation curve: repayment target and bonus (ADR 0012)

Each spoke carries a three-parameter liquidation curve, stamped with defaults at spoke creation and tunable per spoke through the timelocked `set_spoke_liquidation_curve` ([`contracts/controller/src/positions/liquidation/math.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/math.rs), [ADR 0012](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0012-per-spoke-liquidation-curve.md)):

| Parameter | Meaning | Default |
|---|---|---|
| `liquidation_target_hf_wad` | HF a liquidation aims to restore | `1.02 WAD` |
| `hf_for_max_bonus_wad` | HF at or below which the max bonus applies | `target / 2` (`0.51 WAD`) |
| `liquidation_bonus_factor_bps` | Scales the bonus increment between base and max | `10_000` (1.0x — reproduces flat-bonus behavior) |

The bonus interpolates linearly from the account's base bonus toward its max as HF falls from the target toward `hf_for_max_bonus_wad`: `scale = (target - hf) / (target - hf_for_max_bonus)`, clamped to `[0, 1]`, and the bonus increment (`max - base`) is scaled by `scale` and then by `bonus_factor`. Default parameters reproduce the pre-curve flat-bonus behavior byte for byte; tightening the curve makes a barely-underwater account pay less bonus and a deeply-underwater one pay more, which is the incentive a liquidator needs exactly when bad debt risk is highest.

`estimate_liquidation_amount` prices the repayment in up to three tiers:

1. **Primary** — repay toward the curve's target HF. Accepted only if it fully restores `HF >= 1.0`.
2. **Deep-insolvency check** — if the primary tier can't restore solvency, the protocol first checks whether the largest possible seizure (the base tier below) still leaves the account underwater but strictly healthier than before. If so, that seizure applies immediately: a partial target can't do any better when even a full-collateral seizure won't fix the account.
3. **Fallback** — otherwise, retry toward a lower target (`target - 0.01 WAD`) without requiring full restoration.
4. **Base (max-collateral)** — the last resort: the largest repayment the account's collateral supports at the base bonus, capped at total debt.

Bonus bounds are per account. The base bonus is the collateral-value-weighted average of each position's configured bonus. The max bonus is the largest bonus that keeps `effective_threshold * (1 + bonus) <= 1` (`max_bonus_for_threshold`), where `effective_threshold` is the account's weighted-collateral-to-collateral proportion. Base is clamped to max so the interpolation range stays non-negative.

Total seizure is `repay_usd * (1 + bonus)`, distributed across the account's collateral pro-rata by USD value, then converted to each asset's native units. Each asset's seizure is capped at the position's actual balance. The base side floor-divides so the bonus side absorbs rounding before the protocol fee applies, and `protocol_fee <= seized_amount` holds. A full-position seizure uses the pool's half-up conversion to match the pool's full-close rounding and avoid a sub-unit residue that would trip the dust gate; partial seizures floor.

## Bad-debt socialization with an index floor

A stressed account can keep collateral so small that the liquidation bonus alone exceeds the residual collateral value. No rational liquidator closes the rest, so the remaining debt is uncollectable. Rather than leave it on the books or pause the market, the protocol socializes the loss across that market's suppliers by reducing the supply index. [[Architecture Decisions]] records this as ADR 0007 ([`architecture/decisions/0007-bad-debt-socialization-with-index-floor.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0007-bad-debt-socialization-with-index-floor.md)).

Trigger (`is_socializable_bad_debt`): after liquidation, an account is socializable when

```text
debt > collateral  AND  collateral_usd_wad <= BAD_DEBT_USD_THRESHOLD (5 USD WAD)
```

When triggered, `execute_bad_debt_cleanup` ([`contracts/controller/src/positions/liquidation/bad_debt.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/bad_debt.rs)) collects every supply (`Deposit`) and debt (`Borrow`) position into one batch and seizes it all in a single cross-contract call to the pool. It emits `CleanBadDebtEvent { account_id, total_borrow_usd_wad, total_collateral_usd_wad }` and removes the account.

Only the `Borrow`-side seizures move the index. A `Deposit` seizure adds the scaled amount to pool revenue with no index motion. A `Borrow` seizure unscales the debt and calls `apply_bad_debt_to_supply_index` ([`contracts/pool/src/interest.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/interest.rs)):

```text
total_supplied_value = supplied * supply_index
capped               = min(bad_debt, total_supplied_value)
reduction_factor     = (total_supplied_value - capped) / total_supplied_value
new_supply_index     = supply_index * reduction_factor
```

The final write floors at `SUPPLY_INDEX_FLOOR_RAW` (`= WAD`, i.e. `10^18` raw RAY, or `10^-9` in decimal terms). This is the only path that lowers the supply index. Revenue-accrual paths short-circuit when `index <= floor`, so a near-zero index cannot cause a divide-by-zero in `scaled * index / RAY` reconstruction.

A severe single-step index drop has no dedicated on-chain event, and the pool does not self-pause. Operators detect it from the emitted market-state snapshot and can pause manually.

`clean_bad_debt(caller, account_id)` is a **permissionless** standalone path that requires no flash loan in progress; `caller.require_auth()` only records who submitted it, and the call is deliberately not gated by the pause guard, so stranded bad debt can be crystallized even while a market is paused. It reverts with `DebtPositionNotFound` if the account carries no debt, and `CannotCleanBadDebt` if the account isn't actually socializable — a caller can only apply an already-realized loss, never manufacture one. Keepers are the expected callers but hold no privileged role on this entrypoint.

```text
HF < 1.0 WAD? -- no --> revert HealthFactorTooHigh
   | yes
   +-> try primary tier (target HF, full restore) --works-----+
   |       | does not work                                    |
   +-> deep-insolvency check (max seizure still helps?) ------>+--> repay debt
   |       | no                                                |
   +-> try fallback tier (target - 0.01 WAD) --works---------->+
   |       | does not work                                     |
   +-> base tier (max collateral, last resort) ----------------+
                                      |
                                      v
                seize collateral + bonus -> protocol fee on bonus
                                      |
              bad-debt threshold met? -- no --> persist account state
                                      | yes
              socialize loss into supply index -> remove account
```

## See also

- [[Accounting and Numeric Domains]]
- [[Oracle System]]
- [[Controller]]
- [[Protocol Invariants]]
