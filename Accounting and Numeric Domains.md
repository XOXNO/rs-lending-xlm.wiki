# Accounting and Numeric Domains

This reference defines the units and rounding used to turn lending shares into token amounts and risk values. For the effect on balances over time, start with [[Interest Rates]].

## Units

| Quantity | Representation |
| --- | --- |
| Token transfers, market cash, supply and borrow caps | Native token base units |
| Supply shares, debt shares, indexes, rates, utilization, rate-engine asset values | RAY: `10^27` |
| USD values, prices per whole token, health factor | WAD: `10^18` |
| Risk ratios, reserve factor, fees | BPS: `10,000` equals 100% |
| Interest-accrual time | Milliseconds; one year is `31,556,926,000` ms |

For example, a 7-decimal token represents one whole token as `10^7` base units. One RAY represents an index of 1.0; `0.05 * RAY` represents a 5% annual rate. A token amount, a USD value, and an index are different quantities even when all three use integers.

## Shares and token amounts

A position stores shares against its market's supply or borrow index. Multiplying shares by the index produces a RAY-denominated asset value, not a transfer amount. A second conversion returns native token units.

The expressions below describe rounding of the complete fraction. They do not imply unchecked Rust multiplication.

```rust
let amount_ray = token_units * 10_i128.pow(27 - token_decimals);
let value_ray = round(shares_ray * index_ray / RAY);
let token_units = round(value_ray / 10_i128.pow(27 - token_decimals));
let shares_ray = round(amount_ray * RAY / index_ray);
```

| Conversion | Rounding |
| --- | --- |
| Mint supply shares from a deposit | Floor |
| Burn supply shares for a partial withdrawal | Ceil |
| Mint debt shares for a borrow | Ceil |
| Burn debt shares for a partial repayment | Floor |
| Pay a supply claim in tokens | Floor at both conversion steps |
| Calculate tokens needed to close all debt | Ceil at both conversion steps |
| Display a position balance | Half-up at both conversion steps |

A withdrawal request at least as large as the displayed supply balance burns all its shares and pays the floor-valued amount. Repayment at least as large as the ceiled debt value closes all debt shares and refunds excess. Positive supply or debt mints, and positive withdrawal or net-repayment burns, reject a zero-share result.

The displayed balance can therefore differ from the amount paid on withdrawal or needed for a complete debt close. Use the relevant operation's rounding rule when preparing a transaction.

## Same-market settlement

Repaying debt from collateral in the exact same hub market burns supply and debt shares without moving tokens or changing cash.

```rust
let overlap = min(requested_tokens, min(floor(supply_value), ceil(debt_value)));
```

A side closes fully only when the overlap exhausts its conservative value. Otherwise, the supply burn rounds up and the debt burn rounds down, each capped at the held shares. Positive settlement must burn shares on both sides. See [[Strategies]].

## Revenue and backing

Revenue shares are included in total supply shares. Minting protocol revenue increases both totals equally; a revenue claim burns both equally. Reclassifying seized collateral as revenue leaves total supplied shares unchanged.

```rust
let revenue_tokens = floor(revenue_share_value);
let payout = min(cash, revenue_tokens);
let burned = if payout == 0 {
    0
} else if payout == revenue_tokens {
    revenue_shares
} else {
    ceil(revenue_shares * payout / revenue_tokens)
};
```

No payout means no burn. A positive payout with zero share burn rejects. Other market guards can still prevent the claim.

Market backing is assessed in native units:

```rust
let shortfall = max(0, floor(total_supply_value) - (cash + ceil(total_debt_value)));
```

The implementation uses saturating addition and subtraction for this check. A positive shortfall blocks new supply. Recapitalization fills at most the shortfall, refunds excess, and mints no shares. The cash, utilization, backing, and zero-supply-with-debt checks serve different purposes; they do not establish a single exact balance-sheet equality after every operation. See [[Central Pool]].

## Interest calculation

Accrual converts annual borrow APR to a per-millisecond rate, then approximates exponential growth through the eighth-order Taylor term. Elapsed time is split into chunks of at most one year; each chunk uses its starting utilization and recalculates the rate. Rate selection and the compounding series use half-up arithmetic.

Borrower interest is the difference between half-up-valued debt at the new and old indexes. The reserve factor allocates a half-up protocol fee; the remainder is the supplier reward. The supply-index update floors the resulting total value per share and respects the old index and the index ceiling. Reward not represented by that index increase joins the protocol reward. Revenue-share conversion then floors at the new supply index and is capped by remaining total-share capacity. Exact conservation of booked value is not guaranteed after these floors and caps.

The projections and mutations use the same accrual calculation. Timing can still change results: rates are fixed within each chunk, and integer rounding and Taylor approximation depend on the partition. There is no general guarantee of equality, monotonicity under finer partitioning, or an exact continuous exponential bound.

## Risk valuation

Valuation converts shares to a RAY asset value, rescales that value to WAD, then multiplies by the USD price. Collateral used in borrowing and health checks rounds down at every step; debt used in those checks rounds up. Collateral weighting also rounds down.

```rust
let asset_ray = round(shares_ray * index_ray / RAY);
let asset_wad = round(asset_ray / 1_000_000_000);
let value_usd_wad = round(asset_wad * price_wad / WAD);
let health_factor_wad = floor(weighted_collateral_wad * WAD / debt_wad);
```

Health factor saturates at `i128::MAX`; debt-free accounts use the same sentinel. Unweighted collateral used for liquidation proportions and dust eligibility rounds half-up. The rules for LTV, stored thresholds, and liquidation eligibility are explained in [[Health Factor and Collateral]] and [[Risk and Liquidations]].

## Numeric limits

| Bound | Value and consequence |
| --- | --- |
| Listed token decimals | `3..=18`; token-to-RAY upscaling is exact |
| Initial supply and borrow indexes | `10^27` |
| Supply and borrow index ceiling | `10^36` |
| Supply-index floor after bad-debt socialization | `10^24` |
| Maximum annual borrow rate | `2 * RAY`, or 200% APR |
| Maximum configured flash-loan fee | 500 BPS, or 5% |
| Maximum configured positions per side | 5 supply positions and 5 debt positions |

At the supply-index floor, the same deposit needs up to 1,000 times as many shares as at the initial index. The floor prevents division by a zero index; it does not guarantee backing. Bad-debt losses can leave residual claims that require recapitalization.

Amounts must be nonnegative at protocol boundaries. Multiplication and division use checked arithmetic with an exact wider intermediate when needed. Overflow rejects except at explicitly saturating operations; division by zero rejects. Half-up rounds a nonnegative exact half upward. Signed decimal downscaling rounds exact halves away from zero.

Caps must fit the token-to-RAY domain. Even valid caps and bounded indexes do not guarantee that all future accrued values fit: value overflow can occur before an index reaches its ceiling, and mutations that accrue first can then fail. At the borrow-index ceiling, further accrual creates no borrower interest.

For full equations, fee rounding, cap conversion, and arithmetic limits, see the [formulas reference](https://github.com/XOXNO/rs-lending-xlm/blob/main/docs/reference/formulas.md).

## Related reading

- [[Interest Rates]] — utilization, accrual, and supplier returns.
- [[Central Pool]] — custody, cash, and protocol revenue.
- [[Protocol Invariants]] — constraints across the protocol.
