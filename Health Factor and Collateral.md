# Health Factor and Collateral

Collateral supports an account's borrowing. Two measures control its use: loan-to-value (LTV) limits borrowing capacity, and health factor determines whether debt is eligible for liquidation.

Each account belongs to one spoke. The spoke defines which markets it accepts and their risk parameters. A supplied asset's value, its risk parameters, and the account's debt together determine the available borrowing capacity.

## Borrowing capacity

LTV is the portion of collateral value that can support debt. For example, `$1,000` of collateral with `70%` LTV supports up to `$700` of debt before other limits apply.

For several collateral positions, the account adds their weighted values:

```text
borrow_capacity = sum(collateral_usd × effective_LTV)
debt_usd <= borrow_capacity
```

Effective LTV is the smaller of a position's stored LTV and liquidation threshold. This matters when a listing change refreshes LTV while the position retains an older liquidation threshold.

Borrowing capacity is not a promise of available cash. Market reserves, utilization, supply and borrow caps, asset restrictions, and position limits can further restrict an action. See [[Managing Positions]].

## Health factor

The liquidation threshold is the portion of collateral value counted when checking liquidation eligibility. Each admitted listing has a threshold above its LTV, leaving a buffer between borrowing capacity and liquidation.

Health factor compares threshold-weighted collateral with debt:

```text
weighted_collateral = sum(collateral_usd × liquidation_threshold)
health_factor = weighted_collateral / debt_usd
```

| Account state | Meaning |
|---|---|
| Debt exists and health factor is at least `1` | Not eligible for ordinary liquidation |
| Debt exists and health factor is below `1` | Eligible for liquidation, subject to prices and execution restrictions |
| No debt | Health factor is treated as infinite |

For example, `$1,000` of collateral with an `80%` threshold and `$700` of debt has a health factor of about `1.14`. If that collateral falls to `$875`, health reaches `1`. Any further decline makes the account eligible for liquidation, assuming the debt and threshold stay unchanged.

Borrow interest can increase debt even when the owner takes no action. Falling collateral prices or rising debt-asset prices can also reduce health. A health factor above `1` measures the account at the prices and indexes used for that calculation; it does not protect against later changes.

## Checks when changing a position

Borrowing, ordinary withdrawal, and account strategies check the final account after pool settlement. When debt remains, all three conditions must hold:

1. LTV-weighted collateral covers total debt.
2. Health factor is at least `1`.
3. LTV-weighted collateral meets the configured minimum, if enabled.

The minimum defaults to `$5` of LTV-weighted collateral. Governance can change it; `0` disables this floor. A debt-free account skips these numerical checks. Supply, repayment, and liquidation have separate rules and do not universally run this final check.

## How parameter changes affect existing collateral

Supply positions store LTV, liquidation threshold, bonus, and protocol fee parameters. Account health uses these stored parameters, so a listing edit does not instantly replace every existing position's liquidation terms.

Listed LTV values refresh before the final borrowing, withdrawal, and strategy risk checks. Permissionless threshold maintenance can also refresh LTV alone, without loading debt or pricing the account.

A full refresh considers the liquidation threshold, bonus, and fee together. With debt present, a lower threshold, higher bonus, or lower protocol fee applies only if the hypothetical account health remains at least `1.05`; otherwise that tuple is retained. Full threshold maintenance also requires final health of at least `1.05`. Supply can perform this gated refresh before adding collateral, so a supply transaction may require prices when those terms change.

## Price and rounding rules

Collateral used for risk checks and its weights round down. Debt used for risk checks rounds up, and the final health-factor division rounds down. These directions keep rounding from making an unhealthy account appear healthy.

Unweighted total collateral, including the total used for bad-debt cleanup, uses half-up rounding. It is not interchangeable with the conservative collateral totals above.

Contract values for USD and health factor use WAD (`10^18`). Debt-free health and ratios too large for the integer domain return `i128::MAX`. See [[Accounting and Numeric Domains]] for scales and conversions.

Required prices fail closed: an invalid feed stops the calculation. Repayment does not require prices, and debt-free withdrawal skips them. See [[Oracle System]] for source validation and [[Risk and Liquidations]] for liquidation consequences.

## Reference

- [Risk totals and conservative valuation](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/risk/totals.rs)
- [Parameter refresh rules](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/risk/params.rs)
- [Final account gates](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/risk/validation.rs)
