# Risk and Liquidations

Liquidation repays an unhealthy account's debt and takes collateral in return. The collateral includes a bonus, so liquidation reduces the borrower's assets as well as their debt.

An account with debt becomes eligible when its health factor falls below `1`. Read [[Health Factor and Collateral]] for the calculation and [[Managing Positions]] for ways to add collateral or repay debt.

## Who can liquidate

Any caller who authorizes their repayment can liquidate an eligible account, including the account's owner. A debt-free account or an account with health factor at least `1` cannot be liquidated.

Liquidation needs valid prices for the account's positions. A required price that is missing, stale, invalid, or outside the configured tolerance stops the transaction. An estimate uses the same planning rules as execution, but prices, balances, and available liquidity can change before submission.

## Repayment and collateral

The liquidator specifies positive debt payments. The controller merges duplicate market entries and limits repayment to the debt owed and the amount allowed by the liquidation calculation. Planned excess is not taken from the liquidator; an estimate reports it as unused input.

Debt reduction uses the tokens the pool actually receives. If a token delivers less than the planned amount, the controller reduces the collateral award in proportion to the received USD value. Requested payment alone does not entitle the liquidator to collateral.

Collateral is taken across the account's supply positions in proportion to their USD values. Each position's seizure is capped at its held balance. The protocol takes a fee from the bonus, and the liquidator receives the remainder; the fee does not apply to repayment principal. Rounding and insufficient collateral can reduce the effective bonus or leave a small repayment with no payable seizure.

### Choosing how to receive collateral

| Mode | Result | Requirements |
|---|---|---|
| `Transfer` | The pool pays underlying tokens, after the protocol fee | Enough tracked cash for the payout |
| `Credit(account_id)` | Supply shares move to another account, after the protocol fee | A different account in the same spoke, in Normal mode, controlled by the liquidator as owner or active delegate |
| `Credit(0)` | A receiving account is created for the liquidator | The receiver uses the liquidated account's spoke, including a deprecated spoke |

Normal mode is the ordinary lending-account mode created by supply. Credit mode needs no collateral cash. It preserves total pool supply shares: seized shares become receiver shares plus protocol revenue. The receiver must have room within its supply-position limit. Entry supply caps and collateral-entry permissions do not block this share transfer.

Existing receiver positions retain their own risk parameters. A new receiver position uses the current listing, so credit does not copy the liquidated account's potentially more generous terms. Credit to the liquidated account itself is forbidden.

## Repayment target and bonus

Each spoke sets a target health factor and a curve that increases the quoted bonus as health falls. These are configuration defaults, not a guarantee that every account uses them:

| Parameter | Default |
|---|---:|
| Target health factor | `1.10` |
| Health factor at which the curve reaches its full bonus increment | `0.80` |
| Bonus increment factor | `10,000 BPS` (`100%`) |

The account's base bonus is the collateral-value-weighted average of its stored bonuses. The maximum follows its effective liquidation threshold. Between the target and the maximum-bonus health factor, the curve interpolates the increment from base to maximum and applies the configured factor.

The calculation also limits the bonus when needed to avoid worsening health during a partial liquidation. It normally sizes repayment toward the target, capped by collateral backing and total debt. It quotes a full debt close when the base bonus cannot satisfy that health-preserving ceiling, or when the calculated partial close would leave more than zero but less than `$5` of debt.

The payment plan must cover full debt when the health-preserving ceiling is nonnegative but below the base bonus. A smaller plan fails with `FullCloseRequired`, allowing only a rounding-sized valuation difference. Actual debt reduction still follows measured receipts, so an under-delivering token can leave debt. Other cases can accept partial plans. Neither a successful liquidation nor the target calculation guarantees that the account finishes healthy.

## Pauses and restrictions

Global pause leaves liquidation available, but individual asset restrictions still apply:

| Restriction | Liquidation effect |
|---|---|
| Debt asset is `paused` | Its repayment leg is blocked |
| Debt asset is `frozen` | Repayment remains allowed |
| Collateral is `paused` or `frozen` | Seizure remains allowed |
| Collateral is `no_seize` | Its nonzero seizure leg is blocked |
| Flash-loan guard is active | Liquidation is blocked |

Because seizure is proportional across collateral, a blocked collateral leg can stop the whole liquidation. Credit mode addresses cash shortages; it does not bypass `no_seize` or price validation.

## Bad-debt cleanup

Bad debt is debt that exceeds the account's remaining collateral value. Permissionless cleanup is available when both conditions hold:

```text
debt_usd > collateral_usd
collateral_usd <= 5
```

Liquidation checks these conditions afterward. Anyone can also call `clean_bad_debt` with their own authorization. Governance can use the owner-only `force_socialize_bad_debt` operation for an insolvent account without the `$5` collateral limit; its authorization and delay are described in [[Governance and Timelock]].

Both cleanup paths require outstanding debt, readable account and NFT ownership state, valid prices, and no active flash-loan guard. Global pause and listing flags do not block standalone cleanup.

Cleanup takes every remaining supply and debt position. It reclassifies collateral shares as protocol revenue, writes off debt in each debt position's own market, releases spoke usage, and removes the account and its NFT atomically. It does not first net supply against debt in the same market. The cleanup event reports the account's USD debt and collateral totals before removal.

### How suppliers bear the loss

Writing off debt reduces that market's supply index, lowering the value of all its supply shares, including protocol revenue shares. Seizing collateral into revenue does not itself move the index. The loss remains within the affected hub-asset market.

The supply index has a fixed floor of `10^24` raw RAY, equal to `0.001`. The floor prevents conversion through a zero index but can leave claims above the market's remaining backing. Writeoff does not necessarily lower an index already at the floor, and it does not automatically pause the market.

Recapitalization adds funds against a backing shortfall. It does not restore the lost supply index or recreate the removed account. See [[Central Pool]] and [[Accounting and Numeric Domains]] for backing, reserves, and loss accounting.

## Integration reference

Partial token seizures round down; full closes use the pool's full-close conversion. Planned positive transfer-mode fees have a minimum of one smallest token unit, capped by the gross withdrawal; reduced receipts can scale that fee down further. Credit-mode fees round up in shares, and receiver credit is the exact remainder.

Liquidation reports measured repayment USD in `LiquidationEvent`, followed by position updates and any cleanup event. Monitor market snapshots for index losses and backing shortfalls; the index floor is not evidence of solvency.

- [Liquidation entry and receiver rules](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/mod.rs)
- [Repayment target and bonus calculation](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/curve.rs)
- [Repayment, seizure, and fee rounding](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/positions/liquidation/math.rs)
- [[Protocol Invariants]]
