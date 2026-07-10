# Oracle System

How the protocol prices assets through two independent providers, cross-checks them against a tolerance band, and decides per flow whether a price read happens at all.

Every solvency-relevant operation depends on price honesty: borrow, withdraw with debt, liquidation, and account-threshold migration. A stale, wrong, or manipulated price can create bad debt or a wrongful liquidation. Each asset resolves through one or two independent providers, cross-checked against a per-market tolerance band, with oracle exposure decided per flow rather than by a runtime switch.

Source of record: [ADR 0003](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0003-oracle-dual-source-with-tolerance-bands.md) (price resolution) and [ADR 0004](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0004-cache-permissiveness-policy.md) (which flows read a price at all). Implementation: [`contracts/controller/src/oracle/`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle).

## Resolution overview

Prices resolve through `oracle::token_price` ([`contracts/controller/src/oracle/price.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/price.rs)), normalized to USD WAD. Each market declares a `MarketOracleConfig` carrying a `strategy`, a `primary` source, an optional `anchor` source, sanity bounds, and a tolerance band.

```text
read primary (+ anchor)  ->  tolerance band check  ->  sanity bounds  ->  USD WAD price
```

## Providers

Three interchangeable providers ship today. Any can be the `primary` or the `anchor`. Definitions live in [`contracts/controller/src/oracle/providers/`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/providers).

| Provider | Kind | Read modes | USD base requirement | Staleness bound |
| --- | --- | --- | --- | --- |
| Reflector | `ReflectorSep40` (SEP-40) | `Spot` or `Twap(records)` | Must read a USD base (`base() == USD`), else `InvalidOracleBase` | Market-level `max_price_stale_seconds` |
| RedStone | `RedStonePriceFeed` (pull-based, by `feed_id`) | spot | USD-denominated by construction | Per-source `max_stale_seconds`, fixed `REDSTONE_DECIMALS` |
| Xoxno | `XoxnoPriceFeed` (first-party adapter, by `feed_id`) | spot | USD-denominated by construction | Per-source `max_stale_seconds`, decimals probed from the adapter's SEP-40 `decimals()` at listing |

Reflector aggregates CEX feeds and derives DEX feeds, read as spot or as a TWAP over a requested record count (at most `MAX_TWAP_RECORDS` = 12, requiring sufficient non-empty history). RedStone is a pull-based feed identified by a `feed_id`, carrying its own staleness bound and dual publish/write timestamps. Xoxno is the protocol's own [`xoxno-oracle-adapter`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/xoxno-oracle-adapter) — a self-hosted, N-of-M-signed contract serving the RedStone wire shape — listed under its own variant so it counts as an independent provider next to both external ones; see [[Security]] for its trust model.

## Strategies

Each market sets its strategy through `OracleStrategy`:

| Strategy | Behavior |
| --- | --- |
| `Single` | Uses the primary source with no cross-check. |
| `PrimaryWithAnchor` | Reads both sources and cross-checks them against the tolerance band. |

### Diversity rules for `PrimaryWithAnchor`

`validate_oracle_config_shape` enforces two rules on a `PrimaryWithAnchor` pair.

Primary and anchor must not read the same feed, compared by feed identity (provider, contract, asset/feed key) and ignoring policy-only fields such as `max_stale_seconds`, else `GenericError::InvalidExchangeSrc`. RedStone and Xoxno share a wire ABI, so the same `(contract, feed_id)` pair counts as the same feed across the two variant names. This check always applies.

In production builds (`not(feature = "testing")`), the pair must also cross providers — any two of Reflector, RedStone, and Xoxno. That puts the two sources behind independent trust boundaries, so one provider's failure moves only one side and trips the deviation check instead of both prices sliding together. A same-provider pair, such as Reflector spot against Reflector TWAP, shares one trust boundary and fails this rule. The pair must also never share a contract address across variants: the dual-ABI Xoxno adapter listed once as a Reflector-shaped source and once as a Xoxno source would be one aggregation state posing as two opinions.

Production also requires a non-spot (TWAP) Reflector primary when an anchor is present; a spot primary paired with an anchor reverts `GenericError::SpotOnlyNotProductionSafe`. RedStone and Xoxno always read spot, so they can only sit on the anchor leg of a production `PrimaryWithAnchor` pair, never the primary.

### Sanity-band guardrail for `Single` markets

A `Single` market has no second source to cross-check against, so its listing-time sanity band is the only defense against a bad price. `validate_single_source_sanity_band` caps that band, measured as the midpoint-relative half-width `(max_wad − min_wad) / (max_wad + min_wad)`, at `MAX_SINGLE_SOURCE_SANITY_BAND_BPS` = 1000 (10%). Wider bands revert `OracleError::SanityBandTooWideForSingleSource` at listing time.

This applies regardless of read mode: a `Single` market can use a spot Reflector, RedStone, or Xoxno primary as long as its band is tight. That's what makes single-source listings viable for slow-moving RWA feeds (e.g. NAV prices), where a TWAP would smooth nothing new. `PrimaryWithAnchor` markets are exempt from this cap: the anchor's tolerance check at read time is their second opinion.

## Tolerance band and final-price selection

Each market stores one `OraclePriceFluctuation { upper_ratio_bps, lower_ratio_bps }`, built from a single `tolerance_bps` input by `validate_and_calculate_tolerances`, which enforces `MIN_TOLERANCE`/`MAX_TOLERANCE` (150–2,500 BPS, i.e. 1.5%–25%).

Under `PrimaryWithAnchor`, an anchor is mandatory at listing time — a `PrimaryWithAnchor` config with no anchor is rejected before it can be stored, so there is no runtime "missing anchor" case. With both prices in hand, `tolerance::calculate_final_price` computes the primary/anchor ratio in BPS:

- Inside the band, return the midpoint of the two prices.
- Outside the band, revert `OracleError::UnsafePriceNotAllowed`.

There is no permissive fallback: a `PrimaryWithAnchor` read either blends within the band or reverts, never quietly falls back to one side. Under `Single`, the primary price is returned directly, gated by the sanity-band guardrail above instead of a cross-check.

## Oracle exposure by flow

Price resolution itself (ADR 0003) is uniformly fail-closed — `token_price` never returns a degraded price, and no runtime switch loosens that. The remaining design question is which flows call it at all, and ADR 0004 answers it structurally, at the call site, rather than through a policy value threaded through the transaction:

- A flow that cannot increase risk and doesn't need a live valuation skips the oracle entirely. `repay` never prices anything. A debt-free `withdraw` skips the post-pool risk gate outright, so a user can always exit a position that owes nothing, even during an oracle outage.
- A flow whose outcome depends on solvency calls `calculate_account_risk_totals`, which resolves every priced position through the strict, fail-closed path: `borrow`, a debt-bearing `withdraw`, `liquidate`, `clean_bad_debt`, and any strategy leg that leaves the account with debt.
- Views that resolve a price use the same strict path as mutations, and shouldn't be read as proof that a following mutation will succeed — a mutation re-evaluates state at its own ledger.

| Flow | Reads the oracle? |
| --- | --- |
| `supply` | No |
| `borrow` | Yes — fail-closed |
| `withdraw` without debt | No |
| `withdraw` with debt | Yes — fail-closed |
| `repay` | No |
| `liquidate` / `clean_bad_debt` | Yes — fail-closed |
| strategy flows | Yes, if the resulting account carries debt |
| price-resolving views | Yes — fail-closed |

An earlier design threaded a runtime `OraclePolicy` enum (`RiskIncreasing` / `RiskDecreasing` / `Repay` / `Liquidation` / `View`) through the cache, with permissive variants that could accept a stale or out-of-band price on specific flows. That type is gone: price resolution has one fail-closed path with no permissive variant, and the flow-level distinction now lives entirely in whether a code path calls price resolution, not in a value passed into it. Providers are still read without `try_` — a provider trap propagates and reverts the transaction, and a risk-bearing flow never substitutes a single source for a failed one.

## Unconditional gates

These apply on every read, with no flow-level exception:

| Gate | Behavior |
| --- | --- |
| Clock-skew | `observation::check_not_future_at` rejects a feed timestamp more than `MAX_FUTURE_SKEW_SECONDS` (60s, future side only) ahead of the ledger clock with `OracleError::PriceFeedStale`. |
| Positive price | A non-positive price reverts with `InvalidPrice`. |
| Configured market | An asset with no oracle entry reverts `PairNotActive` before pricing starts; the `pending_for` self-pointer sentinel reverts `OracleNotConfigured`. |
| Sanity bounds | Every read rejects a final price outside `[min_sanity_price_wad, max_sanity_price_wad]`, or an unconfigured window, with `OracleError::SanityBoundViolated`. |

Past-side staleness is bounded per source and clamped to `[MIN_PRICE_STALE_SECONDS, MAX_PRICE_STALE_SECONDS]` (60s to 86,400s) at listing time.

## Per-spoke oracle override

A spoke normally prices a hub asset through the hub-level `MarketOracleConfig` above. A spoke can instead list its own override config for a specific hub asset (`SpokeAssetConfig.oracle_override`); when set, `Cache::cached_price_for` prices that spoke's position through the override instead of the token-rooted default. This lets a spoke run a different strategy, tolerance, or sanity band for the same underlying asset without touching every other spoke that lists it.

## Listing-time validation

Governance schedules oracle config through `propose(AdminOperation::ConfigureMarketOracle)` and `EditOracleTolerance`, which resolve and validate before scheduling controller `set_market_oracle_config`; the controller re-checks quote-market invariants at execution before persisting. Validation lives in `contracts/governance/src/validate/{oracle_config.rs, oracle_probe.rs, tolerance.rs}` and covers: strategy/anchor coherence, primary/anchor diversity, the production spot-primary rule, the `Single`-market sanity-band cap, token decimals, staleness and sanity bounds, and a live feed read per source. For a Reflector source: USD base, oracle decimals in `[1, 18]`, resolution bounds, a live `lastprice`, and TWAP history sufficiency. For a RedStone source: a staleness bound, the fixed 8-decimal RedStone width, and a live `read_price_data` validated on its package and write timestamps. For a Xoxno source: the same feed probe, except decimals are read live from the adapter's SEP-40 `decimals()` and stored. `EditOracleTolerance` re-validates only the tolerance input and does not re-probe sources. See [[Governance and Timelock]] for the schedule and execute flow.

## Residual risks

The cross-provider check defends against one provider failing. It does not catch a correlated failure that moves both providers the same way, such as a shared upstream exchange, nor a manipulation small enough to stay inside the tolerance band. Band widths and sanity bounds bound those residual risks rather than removing them. Selecting economically independent feeds and conservative bands stays an operator listing-time responsibility.

> The protocol is pre-audit. Treat these guarantees as the design intent recorded in ADR 0003, ADR 0004, and the contract source, not as audited properties.

## See also

- [[Governance and Timelock]]
- [[Risk and Liquidations]]
- [[Protocol Invariants]]
- [[Architecture Decisions]]
