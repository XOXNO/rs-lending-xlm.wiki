# Risk and Liquidations

How XOXNO Lending decides an account is solvent, what gates new borrowing, how e-mode changes those gates, and how liquidation and bad-debt socialization work.

All risk math computes in USD WAD. Prices come from the controller's oracle layer, and the active oracle policy (strict for risk-increasing actions and liquidation, looser for risk-decreasing ones) decides which price defenses apply. See [[Oracle System]] for price resolution and [[Accounting and Numeric Domains]] for the numeric model and rounding directions.

## Health factor

The health factor (HF) is liquidation-threshold-weighted collateral divided by total borrow value, in WAD ([`contracts/controller/src/helpers/math.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/helpers/math.rs)):

```text
weighted_collateral = sum(collateral_value * liquidation_threshold_bps / BPS)
total_borrow        = sum(borrow_value)
HF                  = weighted_collateral / total_borrow
```

- `HF >= 1.0 WAD` with debt present: the account is solvent.
- `HF < 1.0 WAD` with debt present: the account is liquidatable.
- No debt: `HF = i128::MAX`, treated as infinite.

The HF uses liquidation thresholds, not LTV. Collateral value is floored at each step, the threshold weighting is floored, and the final division floors (`div_floor`), so rounding slack cannot push a failing account above the `1.0` boundary.

## LTV and liquidation threshold

Two per-asset risk parameters gate two distinct events:

- Loan-to-value (LTV) gates new borrowing. New debt is admitted only while:

  ```text
  post_borrow_total_debt <= sum(collateral_value * loan_to_value_bps / BPS)
  ```

- Liquidation threshold gates liquidation, through the HF above.

Market configuration requires `liquidation_threshold_bps > loan_to_value_bps`, so an account that borrows to its LTV limit still sits above the liquidation boundary. The gap between LTV and threshold is the safety buffer. Using the liquidation threshold for borrow admission would admit too much debt.

Other config bounds enforced at listing ([`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md), §4.1):

| Constraint | Meaning |
|---|---|
| `liquidation_threshold_bps <= BPS` | Threshold cannot exceed 100% |
| `liquidation_threshold_bps * (BPS + liquidation_bonus_bps) <= BPS * BPS` | Seizure ceiling: `threshold * (1 + bonus)` stays `<= 100%` |
| `liquidation_fees_bps <= BPS` | Protocol fee on the bonus cannot exceed 100% |
| `DEFAULT_MIN_BORROW_COLLATERAL_USD_WAD = 5 * WAD` | Minimum LTV-weighted collateral required while debt exists |

The seizure ceiling is a per-asset bound, not a flat maximum bonus. The product `threshold * (1 + bonus)` must stay at or below 100%, so a liquidation cannot be configured to seize more than the position holds.

## E-mode

E-mode groups assets that move together, such as two stablecoins, and gives that group a higher LTV and liquidation threshold so a user can borrow more against closely correlated collateral ([`contracts/controller/src/emode.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/emode.rs)).

- Normal borrowing uses each asset's base market config.
- E-mode borrowing applies the account's active category overrides (`apply_e_mode_to_asset_config`). The category's `loan_to_value`, `liquidation_threshold`, and `liquidation_bonus` replace the asset's base values, and the category's per-asset `is_collateralizable` and `is_borrowable` flags restrict which assets pair together.

E-mode is category-based. `EModeCategory(id)` stores `{ loan_to_value_bps, liquidation_threshold_bps, liquidation_bonus_bps, is_deprecated, assets: Map<Address, EModeAssetConfig> }`, and each market keeps a reverse membership list in `AssetConfig.e_mode_categories: Vec<u32>`. An account opts in by setting `e_mode_category_id` on its `AccountMeta`; id `0` means no e-mode.

`remove_e_mode_category` flags a category deprecated, clears its asset map, and removes the id from each member market. A deprecated category stays readable so existing positions can still price and exit, but new activity is blocked and refresh paths fall back to the position's stored risk params.

## Liquidation flow

`liquidate(liquidator, account_id, debt_payments)` is open to any liquidator beyond authorizing their own debt spend ([`contracts/controller/src/positions/liquidation.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation.rs)). The pipeline runs auth, aggregate, cache, validate, plan, repay, seize, post-check, persist, emit.

1. Authorization and guards. The call requires `liquidator.require_auth()` and reverts if a flash loan is in progress. The liquidator cannot be the account owner.
2. Strict pricing. Prices resolve under `OraclePolicy::Liquidation`, which denies stale sources, unsafe deviation, and TWAP loosening. Outside the last tolerance band, seizure at a single-source price reverts with `UnsafePriceNotAllowed`.
3. HF gate. Liquidation proceeds only when `HF < 1.0 WAD`. A debt-free account or an account at or above `1.0` reverts with `HealthFactorTooHigh`.
4. Plan repayment. The liquidator's aggregated payments are capped at each position's actual debt (computed with a ceiling close-amount), and any excess is refunded. Seizure math uses the normalized `repay_usd`, not the raw payment.
5. Repay and seize. Repaid debt transfers from the liquidator into the central pool, which burns the matching scaled debt. Collateral is seized to the liquidator with bonus, and the protocol fee on the bonus routes to `revenue_ray`.
6. Post-check. The controller re-aggregates totals. If the account is now socializable bad debt it runs cleanup; otherwise it persists both account sides.

### Repayment target, bonus, and bounds

`estimate_liquidation_amount` ([`contracts/controller/src/positions/liquidation_math.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation_math.rs)) chooses how much debt to repay and at what bonus, in three tiers:

1. A `1.02 WAD` HF target. The bonus interpolates linearly from the account's base bonus toward its max as HF falls below the target. The tier is accepted when the post-liquidation HF reaches `1.0`.
2. A `1.01 WAD` HF fallback when the first target cannot restore solvency.
3. A max-collateral fallback for accounts that no target restores. This repays up to the collateral-bounded maximum at the base bonus, gated so it cannot make account health worse (`new_hf < snap.hf`).

Bonus bounds are per account. The base bonus is the collateral-value-weighted average of each position's configured bonus. The max bonus is the largest bonus that keeps `effective_threshold * (1 + bonus) <= 1` (`max_bonus_for_threshold`). Base is clamped to max so the interpolation range stays non-negative.

Total seizure is `repay_usd * (1 + bonus)`, distributed across the account's collateral pro-rata by USD value, then converted to each asset's native units. Each asset's seizure is capped at the position's actual balance. The base side floor-divides so the bonus side absorbs rounding before the protocol fee applies, and `protocol_fee <= seized_amount` holds. A full-position seizure uses the pool's half-up conversion to match the pool's full-close rounding and avoid a sub-unit residue that would trip the dust gate; partial seizures floor.

## Bad-debt socialization with an index floor

A stressed account can keep collateral so small that the liquidation bonus alone exceeds the residual collateral value. No rational liquidator closes the rest, so the remaining debt is uncollectable. Rather than leave it on the books or pause the market, the protocol socializes the loss across that market's suppliers by reducing the supply index. [[Architecture Decisions]] records this as ADR 0007 ([`architecture/decisions/0007-bad-debt-socialization-with-index-floor.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0007-bad-debt-socialization-with-index-floor.md)).

Trigger (`is_socializable_bad_debt`): after liquidation, an account is socializable when

```text
debt > collateral  AND  collateral_usd_wad <= BAD_DEBT_USD_THRESHOLD (5 USD WAD)
```

When triggered, `execute_bad_debt_cleanup` seizes both sides of the account, each `Deposit` and each `Borrow` position, through `pool.seize_position(asset, side, position)`. It emits `CleanBadDebtEvent { account_id, total_borrow_usd_wad, total_collateral_usd_wad }` and removes the account.

Only the `Borrow`-side seizure moves the index. A `Deposit` seizure adds the scaled amount to pool revenue with no index motion. A `Borrow` seizure unscales the debt and calls `apply_bad_debt_to_supply_index` ([`contracts/pool/src/interest.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/interest.rs)):

```text
total_supplied_value = supplied * supply_index
capped               = min(bad_debt, total_supplied_value)
reduction_factor     = (total_supplied_value - capped) / total_supplied_value
new_supply_index     = supply_index * reduction_factor
```

The final write floors at `SUPPLY_INDEX_FLOOR_RAW` (`= WAD`, i.e. `10^18` raw RAY, or `10^-9` in decimal terms). This is the only path that lowers the supply index. Revenue-accrual paths short-circuit when `index <= floor`, so a near-zero index cannot cause a divide-by-zero in `scaled * index / RAY` reconstruction.

A severe single-step index drop has no dedicated on-chain event, and the pool does not self-pause. Operators detect it from the emitted market-state snapshot and can pause manually.

`clean_bad_debt(account_id)` is a `when_not_paused`, `KEEPER`-only standalone path that also requires no flash loan in progress. It applies bad-debt state outside a liquidation event and reverts with `CannotCleanBadDebt` when the account is not socializable.

```text
HF < 1.0 WAD? -- no --> revert HealthFactorTooHigh
   | yes
   +-> try 1.02 HF target --works-----+
   |       | does not work            |
   +-> try 1.01 HF target --works---->+--> repay debt
   |       | does not work            |
   +-> max-collateral fallback ------>+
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

