# Accounting and Numeric Domains

How XOXNO Lending stores balances as scaled shares against per-market indexes, which fixed-point domain each value lives in, and which rounding direction applies at each conversion.

Soroban has no floating-point or decimal type. The protocol stores every fraction as an integer scaled by a fixed factor, and sizes each scale for the precision its job needs. Account positions hold scaled shares rather than current token amounts, so interest reaches every holder by moving one index instead of rewriting accounts.

## Numeric domains

The protocol uses four scales (`common/src/constants/shared.rs`):

| Domain | Scale | Used for |
|---|---:|---|
| Asset-native | token decimals | Token transfers and user-entered amounts (the token-contract boundary) |
| BPS | `10_000` | LTV, liquidation threshold, liquidation bonus, liquidation fees, reserve factor, oracle tolerances |
| WAD | `10^18` | USD values, health factor, normalized oracle prices |
| RAY | `10^27` | Interest rates, supply and borrow indexes, scaled balances |

Constants live in [`common/src/constants/shared.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/common/src/constants/shared.rs) (`RAY = 1e27`, `WAD = 1e18`, `BPS = 10_000`). The typed `Ray`, `Wad`, and `Bps` wrappers in [`common/src/math/fp.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/common/src/math/fp.rs) sit over the core `mul_div` and `rescale` primitives in [`common/src/math/fp_core.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/common/src/math/fp_core.rs).

Token amounts enter and leave protocol math in asset-native decimals. Solvency and prices compute in WAD. Rates, indexes, and stored balances are RAY. Most scale bugs come from comparing an asset-native value to a WAD value, mixing a WAD price with a RAY index, or truncating before converting.

## Scaled balances

A position does not store its current token balance. It stores a scaled balance in RAY against the market's supply or borrow index, and the protocol reconstructs the actual amount at read time:

```text
supply_actual = scaled_supply * supply_index / RAY
borrow_actual = scaled_debt   * borrow_index / RAY
```

For a fixed scaled amount, a higher index reconstructs a higher actual balance. Storage writes update the scaled share; views and solvency checks derive the actual amount from the current index. [[Architecture Decisions]] records this choice in ADR 0002 ([`architecture/decisions/0002-per-side-scaled-balance-storage.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0002-per-side-scaled-balance-storage.md)).

A borrow that scales to zero shares would debit pool cash and transfer real tokens while recording no debt: a free borrow. At an extreme borrow index (bounded by `MAX_BORROW_INDEX_RAY`) a tiny raw amount can floor to zero scaled shares, so `accrue_borrow` rejects any positive raw amount that would mint zero scaled debt with `BorrowRoundsToZeroShares` ([`contracts/pool/src/lib.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/lib.rs)).

### Per-side storage layout

Account state splits into three persistent keys so a supply-only or repay-only flow never reads or writes the unrelated side:

| Storage key | Holds |
|---|---|
| `AccountMeta(account_id)` | owner, e-mode category id, position mode |
| `SupplyPositions(account_id)` | `Map<HubAssetKey, AccountPositionRaw>` |
| `BorrowPositions(account_id)` | `Map<HubAssetKey, DebtPositionRaw>` |

The market's `HubAssetKey` (hub id plus asset address) is the map key, the storage family identifies the side, and the account id is the key discriminant. The collateral side (`AccountPositionRaw`) stores the scaled amount plus an open-time snapshot of the asset's risk parameters (`liquidation_threshold_bps`, `liquidation_bonus_bps`, `loan_to_value_bps`). The debt side (`DebtPositionRaw`) stores only the scaled amount, reading debt-side risk parameters from live market config instead of snapshotting them. Each side map is bounded by `POSITION_LIMIT_MAX = 10`.

## Interest accrues by moving one index

Interest does not touch individual accounts. Before each asset-scoped pool mutation, the pool advances the market's indexes through `global_sync` ([`contracts/pool/src/interest.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/interest.rs)). Because every holder of that market reconstructs from the same index, advancing it credits interest to all suppliers and charges all borrowers in one step, with no per-account sweep.

```text
elapsed time -> utilization -> borrow rate -> compound factor -> borrow index
borrow index -> accrued interest -> supplier rewards (-> supply index)
                                 -> protocol fee   (-> revenue_ray)
```

Index invariants ([`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md)):

- The borrow index does not decrease during accrual. The interest factor is `>= RAY`, so `new_borrow_index >= old_borrow_index`. The rate model is capped by `MAX_BORROW_RATE_RAY` (`= 2 * RAY`), and the pool splits long idle intervals into bounded chunks before compounding.
- The supply index does not decrease during normal accrual: `new_supply_index >= old_supply_index`. The one path allowed to lower it is bad-debt socialization (`apply_bad_debt_to_supply_index`), which floors the result at `SUPPLY_INDEX_FLOOR_RAW = 10^18` raw RAY. Revenue accrual stops at or below the floor so a near-zero index cannot divide by zero. See [[Risk and Liquidations]].
- Empty-market utilization is zero. `U = borrowed_actual / supplied_actual`, and if supplied value is zero then `U = 0`, which avoids an undefined rate for a new or emptied market.

### Interest split

Borrow-index accrual creates the interest, and the reserve factor divides it between protocol revenue and supplier rewards:

```text
accrued_interest = new_total_debt - old_total_debt
protocol_fee     = accrued_interest * reserve_factor_bps / BPS
supplier_rewards = accrued_interest - protocol_fee

accrued_interest = supplier_rewards + protocol_fee
```

The pool holds protocol revenue as a scaled supply claim (`revenue_ray`), so it appreciates with the supply index until claimed. The invariant `0 <= revenue_ray <= supplied_ray` holds at all times.

## Conversions and rounding direction

Fixed-point multiplication and division default to half-up rounding unless the call site picks floor or ceil (`mul_div_half_up` in [`common/src/math/fp_core.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/common/src/math/fp_core.rs)):

```text
mul(a, b, precision) = (a * b + precision / 2) / precision
div(a, b, precision) = (a * precision + b / 2) / b
```

Each operation differs from the exact value by at most half a unit in the target precision. Decimal rescaling between domains (`rescale_half_up`, `rescale_floor`, `rescale_ceil`) follows the same rule per direction: upscaling is exact, and downscaling rounds half-up, floor, or ceil as the call site selects.

Where rounding can affect a gate, the protocol rounds against the account so slack cannot loosen a safety check ([`contracts/controller/src/risk/totals.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/risk/totals.rs)):

| Value | Rounding | Reason |
|---|---|---|
| Neutral position value (`position_value`) | half-up at each step | Displays, dust floors, liquidation share proportions |
| Collateral value for a gate (`position_value_floor`) | floor at each step | Slack cannot inflate borrowing capacity or the HF numerator |
| Debt value for a gate (`position_value_ceil`) | ceil at each step | Slack cannot understate what is owed |
| Liquidation-threshold weighting (`weighted_collateral`) | floor | The HF numerator cannot gain from weighting rounding |
| Health factor (weighted collateral / debt) | floor, saturating (`div_floor_saturating`) | HF cannot round upward across the `1.0` boundary; a real but unrepresentable ratio (tiny debt against outsized collateral) saturates to the same `i128::MAX` sentinel as the no-debt case instead of reverting a healthy borrow |

Token-boundary conversions pick direction by who benefits. User-credit legs floor (`rescale_floor`, `to_asset_floor`), and user-debit legs ceil (`rescale_ceil`, `to_asset_ceil`). A liquidation's debt close amount uses a ceiling conversion so a borrower's full debt is never understated.

## Reserve and revenue accounting

- Reserve availability: no operation transfers more liquidity than the pool holds. The cap applies to borrow, withdraw, strategy borrow legs, flash-loan starts, and revenue claims, and the controller checks it before the token transfer.
- Revenue claim: a claim cannot exceed current reserves. When reserves sit below the realized treasury claim, the pool transfers the available amount and burns the matching share of scaled revenue, which preserves `revenue_ray <= supplied_ray`.

## See also

- [[Risk and Liquidations]]
- [[Central Pool]]
- [[Protocol Invariants]]
- [[Architecture Decisions]]
