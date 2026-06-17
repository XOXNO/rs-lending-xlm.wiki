# Oracle System

How the protocol prices assets through two independent providers, cross-checks them against tolerance bands, and applies a per-flow failure policy that fails closed when risk can increase.

Every solvency-relevant operation depends on price honesty: borrow, withdraw with debt, liquidation, and account-threshold migration. A stale, wrong, or manipulated single price can create bad debt or trigger a wrongful liquidation. The protocol prices each asset through two independent providers, cross-checks them against per-market tolerance bands, and chooses a failure policy per flow.

Source of record: [ADR 0003](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0003-oracle-dual-source-with-tolerance-bands.md) and [ADR 0004](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0004-cache-permissiveness-policy.md). Implementation: [`contracts/controller/src/oracle/`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle).

## Resolution overview

Prices resolve through `oracle::token_price` ([`contracts/controller/src/oracle/price.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/price.rs)), normalized to USD WAD. Each market declares a `MarketOracleConfig` carrying a `strategy`, a `primary` source, an optional `anchor` source, sanity bounds, and tolerance bands.

```text
read primary (+ anchor)  ->  tolerance band selection  ->  sanity bounds  ->  USD WAD price
   provider gates              deviation gate               absolute gate
```

## Providers

Two interchangeable providers ship today. Either can be the `primary` or the `anchor`. Definitions live in [`contracts/controller/src/oracle/providers/`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/providers).

| Provider | Kind | Read modes | USD base requirement | Staleness bound |
| --- | --- | --- | --- | --- |
| Reflector | `ReflectorSep40` (SEP-40) | `Spot` or `Twap(records)` | Must read a USD base (`base() == USD`), else `InvalidOracleBase` | Market-level `max_price_stale_seconds` |
| RedStone | `RedStonePriceFeed` (pull-based, by `feed_id`) | spot | USD-denominated by construction | Per-source `max_stale_seconds`, fixed `REDSTONE_DECIMALS` |

Reflector aggregates CEX feeds and derives DEX feeds, read as spot or as a TWAP over a requested record count (at most `MAX_TWAP_RECORDS` = 12, requiring sufficient non-empty history). RedStone is a pull-based feed identified by a `feed_id`, carrying its own staleness bound and dual publish and write timestamps.

## Strategies

Each market sets its strategy through `OracleStrategy`:

| Strategy | Behavior |
| --- | --- |
| `Single` | Uses the primary source with no cross-check. |
| `PrimaryWithAnchor` | Reads both sources and cross-checks them against the tolerance bands. |

### Production diversity rules

For a `PrimaryWithAnchor` pair, `validate_oracle_config_shape` enforces two rules.

First, different feeds. Primary and anchor must not read the same feed, compared by feed identity and ignoring policy-only fields such as RedStone `max_stale_seconds`, else `GenericError::InvalidExchangeSrc`.

Second, different providers in production builds. In non-`testing` builds the pair must cross providers: one Reflector and one RedStone. That places the two sources behind independent trust boundaries, so a single provider's failure moves one side and trips the deviation check instead of both prices sliding together. A same-provider pair such as Reflector spot against Reflector TWAP shares one trust boundary and fails this rule.

### No naked spot under `Single` in production

A `Single` market's primary must carry temporal diversity, so the validator accepts only a Reflector `Twap` primary. It rejects a Reflector `Spot` primary or any RedStone primary (RedStone reads spot) at listing time with `GenericError::SpotOnlyNotProductionSafe`. RedStone must run under `PrimaryWithAnchor`, paired with an anchor.

## Tolerance bands and final-price selection

Each market stores an `OraclePriceFluctuation` with a tight `first` band and a wider `last` band, derived once from the `first_tolerance` and `last_tolerance` inputs by `validate_and_calculate_tolerances`. That function enforces `MIN/MAX_FIRST_TOLERANCE`, `MIN/MAX_LAST_TOLERANCE`, and `first < last`. The `primary` price is the safe price; the `anchor` is the aggregator.

Under `PrimaryWithAnchor`, `tolerance::calculate_final_price` selects:

1. Within the first band, use the safe (primary) price.
2. Within the last band but outside the first, use the midpoint of the two prices.
3. Outside the last band, revert with `OracleError::UnsafePriceNotAllowed`, unless the caller's policy permits an unsafe deviation, in which case fall back to the safe price.

## Fail-closed policy

The protocol response to a degraded oracle is asymmetric. `OraclePolicy` ([`contracts/controller/src/oracle/policy.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/policy.rs)) centralizes the decision, threaded through the `Cache`.

Risk-increasing flows fail closed. `RiskIncreasing` and `Liquidation` deny every loosening: disabled-market, stale-source, unsafe-deviation, degraded-dual-source, and sanity-violation. A missing, stale, or out-of-band source reverts rather than falling back to a single provider. A single-source price cannot drive a borrow or a liquidation, even when one provider fails or is removed while the other is manipulated.

Risk-decreasing and read-only flows degrade gracefully. Supplying more collateral, repaying debt, and views keep working when a feed is stale, deviates beyond a band, serves a degraded TWAP, or misses its anchor, so a user can still rescue a position. A missing primary feed still fails closed even on permissive paths.

The providers are read without `try_`. A provider trap propagates and reverts the transaction. A risk-bearing flow never substitutes a single source for a failed one. ADR 0003 records this no-`try_` design as a deliberate fail-closed choice.

### Policy allowance table

| Policy | Disabled market | Stale source | Unsafe deviation | Degraded dual-source | Sanity violation |
| --- | :---: | :---: | :---: | :---: | :---: |
| `RiskIncreasing` | no | no | no | no | no |
| `Liquidation` | no | no | no | no | no |
| `RiskDecreasing` | no | yes | yes | yes | yes |
| `Repay` | yes | yes | yes | yes | yes |
| `View` | yes | yes | yes | yes | yes |

`Liquidation` matches `RiskIncreasing` byte for byte (all five loosenings denied), kept as a distinct variant for intent and auditing and guarded by `test_liquidation_matches_risk_increasing_allowances`. The protocol does not seize collateral at a price only one source corroborates. A 2026-05-27 revision in ADR 0004 reversed an earlier posture that let liquidation tolerate out-of-band deviation.

### Per-flow assignment (selected)

| Flow | Oracle policy |
| --- | --- |
| `borrow`, `multiply`, `swap_debt` | `RiskIncreasing` |
| `liquidate`, `clean_bad_debt` | `Liquidation` |
| `withdraw` (with debt) | `RiskIncreasing` |
| `withdraw` (debt-free), `supply`, `flash_loan`, `update_indexes`, `claim_revenue`, `add_rewards` | `RiskDecreasing` |
| `repay` | `Repay` |
| views | `View` |

`repay` uses `Repay` so a borrower can always reduce debt, including in a disabled market (`MarketStatus::Disabled`), which only `Repay` and `View` may price. The full table lives in ADR 0004.

Oracle policy is not caller input. Assigning it per flow, rather than as a caller flag or a per-asset switch, keeps it out of the trust boundary. The same asset can sit on both sides of one transaction.

## Cache permissiveness

ADR 0004 answers the second-order question raised by the bands: once a band is exceeded or a feed is stale, what should the protocol do? ADR 0004 rejected both extremes. Strict on all flows would halt the supply, repay, and withdraw paths users rely on to reduce risk. Permissive on all flows would let risk increase under degraded pricing. The per-flow split is the answer.

`Allowances::for_policy` defines the table in one file, and a small set of decision sites reads it: `price.rs` for disabled-market and sanity bounds, `compose.rs` for staleness and anchor fallback, and `tolerance.rs` for deviation. A small, enumerable set of sites keeps the policy tractable for formal verification. See [[Formal Verification]].

## Unconditional gates

Some gates apply on every read, regardless of policy:

| Gate | Behavior |
| --- | --- |
| Clock-skew | `observation::check_not_future_at` rejects a feed timestamp more than `MAX_FUTURE_SKEW_SECONDS` (60s, future side only) ahead of the ledger clock with `OracleError::PriceFeedStale`. |
| Positive price | A non-positive price reverts with `InvalidPrice`. |
| Configured market | The `pending_for` self-pointer sentinel reverts with `OracleNotConfigured`; a `PendingOracle` market reverts with `PairNotActive`. |
| Sanity bounds | Risk-increasing and liquidation reads reject any final price outside `[min_sanity_price_wad, max_sanity_price_wad]`, or an unconfigured window, with `OracleError::SanityBoundViolated`. |

Past-side staleness is bounded per source and clamped to `[MIN_PRICE_STALE_SECONDS, MAX_PRICE_STALE_SECONDS]` (60s to 86_400s) at listing time.

## Listing-time validation

Governance `propose_configure_market_oracle` resolves and validates the config before scheduling controller `set_market_oracle_config`, and the controller re-checks quote-market invariants at execution before persisting. Validation covers strategy and anchor coherence, primary and anchor diversity, the naked-spot `Single` rejection, token decimals, staleness and sanity bounds, and a live feed read per source with provider-specific checks. For a Reflector source: USD base, oracle decimals in `[1, 18]`, resolution bounds, a live `lastprice`, and TWAP history sufficiency. For a RedStone source: a staleness bound and a live `read_price_data` validated on its package and write timestamps. `propose_edit_oracle_tolerance` re-validates only the tolerance inputs and does not re-probe sources. See [[Governance and Timelock]] for the schedule and execute flow.

## Residual risks

The cross-provider check defends against one provider failing. It does not catch a correlated failure that moves both providers the same way, such as a shared upstream exchange, nor a manipulation small enough to stay inside the tolerance bands. The band widths and the sanity bounds bound those residual risks rather than removing them. Selecting economically independent feeds and conservative bands stays an operator listing-time responsibility.

> The protocol is pre-audit. Treat these guarantees as the design intent recorded in ADR 0003, ADR 0004, and the contract source, not as audited properties.

## See also

- [[Governance and Timelock]]
- [[Risk and Liquidations]]
- [[Protocol Invariants]]
- [[Architecture Decisions]]

