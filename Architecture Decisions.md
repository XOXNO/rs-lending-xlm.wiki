# Architecture Decisions

This page indexes the Architecture Decision Records (ADRs) that capture the load-bearing design choices in the XOXNO Lending protocol on Stellar Soroban.

Each ADR states the context that forced a decision, the decision itself, the alternatives weighed and rejected, the consequences (gains and accepted costs), and pointers to the implementing code. They hold the durable rationale behind the contracts. When a design looks surprising, the matching ADR explains why it is shaped that way. Several ADRs carry a `Revisions` section recording how a decision changed, so both the original choice and its current form stay on record.

The records live in [`architecture/decisions/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/architecture/decisions) and the directory [README](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/README.md) holds the canonical index.

Every ADR below is recorded with status **Accepted**. There is no ADR 0008; the numbering skips from 0007 to 0009.

## ADR 0001: Governance, Controller, and Central Pool Boundary

**Status:** Accepted (dated 2026-05-05, revised 2026-06-30).

The protocol uses a three-contract production topology. A **governance** contract owns the controller and schedules validated admin changes through a timelock. A **controller** contract is the user-facing risk authority: account state, spoke configuration, oracle resolution, risk checks, liquidation, strategy and flash-loan orchestration, roles, and pause. A single **central pool** owned by the controller holds custody and stores per-market accounting rows keyed by storage (`PoolKey::Params(HubAssetKey)`, `PoolKey::State(HubAssetKey)`, where `HubAssetKey { hub_id, asset }`). Separating markets by storage key rather than by separate pool contracts lets one batched pool call process several markets at once while account risk and oracle policy stay centralized in the controller. Market creation and price activation are separate steps: creating a market needs a token approval and pool rows for the `HubAssetKey`; an asset only becomes price-active once governance configures its `AssetOracle` entry and the source passes validation. The accepted cost: one pool address holds all listed balances, so a pool-code bug has wide custody impact.

[Read ADR 0001](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0001-controller-pool-ownership-boundary.md)

## ADR 0002: Per-Side Scaled-Balance Storage

**Status:** Accepted (dated 2026-05-05, revised 2026-06-30).

Positions store balances scaled against the market's supply or borrow index at RAY precision, and the contract reconstructs actual amounts at read time (`supply_actual = scaled_supply * supply_index / RAY`). Interest accrues to all holders by index motion through pool market sync instead of per-account writes, which keeps accrual at O(1) per market row. Account state splits into three keys: `AccountMeta` (owner, active spoke id, position mode), `SupplyPositions` (`Map<HubAssetKey, AccountPositionRaw>`), and `BorrowPositions` (`Map<HubAssetKey, DebtPositionRaw>`), so a supply-only or repay-only flow mutates only the side and market it touches. Collateral positions also store the risk parameters used by health-factor, liquidation, and LTV math; those refresh through account-threshold-update flows when spoke risk parameters change. Accepted costs: reads need an index multiply, index updates need guards against degenerate states (see ADR 0007), and large accounts still pay map cost for the side they touch.

[Read ADR 0002](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0002-per-side-scaled-balance-storage.md)

## ADR 0003: Oracle Dual-Source Pricing With Tolerance Bands

**Status:** Accepted (dated 2026-05-05, revised twice: 2026-06-02 and 2026-07-02).

Each asset prices through up to two of three independent providers — Reflector (SEP-40), RedStone (price-feed), and Xoxno (the first-party adapter, RedStone wire shape with listing-time-probed decimals) — composed as a `primary` source and an optional `anchor`, normalized to USD. A market picks an `OracleStrategy`: `PrimaryWithAnchor` reads both sources and cross-checks them against one tolerance band — inside the band it returns the midpoint of the two prices, outside it reverts, with no fallback to a single side. `Single` uses one source with no cross-check — any read shape, spot included — gated instead by a listing-time sanity band capped at ±10% for `Single` markets. Production rules force a `PrimaryWithAnchor` pair to read different feeds, different providers, and different contract addresses, so one provider's failure trips the deviation check instead of both prices sliding together. An unconditional clock-skew gate, per-source staleness bounds, and per-market sanity bounds back every read, and price resolution itself is fail-closed everywhere — there is no permissive read mode (see ADR 0004). Listing-time validation (source shape, live provider probes, tolerance calculation) runs in governance before an oracle config is scheduled, not in the controller; the controller still re-checks quote-market invariants at execution. The 2026-06-02 revision generalized the original fixed `ExchangeSource` topology to this `primary`/`anchor` model and added RedStone, the sanity bounds, and the clock-skew gate. The 2026-07-02 revision dropped an earlier two-tier `first`/`last` tolerance band with a policy-gated fallback in favor of the single binary band described above, and moved listing-time validation from the controller into governance. The 2026-07-10 revision added the Xoxno provider variant for the first-party `xoxno-oracle-adapter`, probing its SEP-40 `decimals()` at listing, and closed the dual-ABI hole with cross-variant same-feed and same-contract guards.

[Read ADR 0003](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0003-oracle-dual-source-with-tolerance-bands.md)

## ADR 0004: Oracle Policy By Flow

**Status:** Accepted (dated 2026-05-05, revised 2026-07-02).

Oracle degradation doesn't get one global response — a flow either needs a price to decide its outcome or it doesn't, and that split is expressed structurally in the call graph rather than by a policy value passed at runtime. A flow that cannot increase risk and doesn't need a live valuation skips the oracle: `repay` never prices anything, and a debt-free `withdraw` skips the post-pool risk gate entirely. A flow whose outcome depends on solvency — `borrow`, a debt-bearing `withdraw`, `liquidate`, `clean_bad_debt`, and any strategy leg that leaves debt on the account — calls `calculate_account_risk_totals`, which resolves every price through the fail-closed path from ADR 0003. There is no flow-level relaxation of oracle strictness: a price read either resolves under the ADR 0003 rules or the call reverts; permissiveness only comes from a flow choosing not to read a price at all. This ADR originally described a runtime `OraclePolicy` enum threaded through the transaction cache, with strict and permissive variants; the 2026-07-02 revision removed that type once price resolution became uniformly fail-closed (ADR 0003), since a policy value that only ever meant "read strictly" or "don't read" was redundant with what the call graph already encoded.

[Read ADR 0004](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0004-cache-permissiveness-policy.md)

## ADR 0005: Validate Strategy Aggregator Output by Balance Delta

**Status:** Accepted (dated 2026-05-05).

The leveraged and rebalancing strategies (`multiply`, `swap_collateral`, `swap_debt`, `repay_debt_with_collateral`) route through an external swap aggregator that the controller treats as untrusted at the boundary. The controller binds `amount_in` to its own measured leg delta rather than to numbers decoded from the opaque swap payload, snapshots its input and output token balances before the router call, and verifies the deltas after: input spend may not exceed the committed amount, and the output delta must be positive. The opaque route bytes pass through unchanged, and the contract never decodes paths, hops, or venues. The router call runs inside the flash-loan single-flight reentrancy guard. Accepted costs: extra `token.balance` reads per swap, and integrators must build route bytes the aggregator can decode.

[Read ADR 0005](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0005-strategy-aggregator-output-validated-by-balance-delta.md)

## ADR 0006: Flash-Loan Settlement by Pool Balance Snapshot

**Status:** Accepted (dated 2026-05-05).

The pool settles a flash loan by snapshotting its own token balance before payout and asserting the post-repay balance equals principal plus fee, so a token balance proves repayment rather than a receiver return value or internal bookkeeping. The pool re-checks reserves, requires a deployed Wasm receiver, asserts the balance stays unchanged across the callback, and pulls `amount + fee` through a self-authorized `transfer_from` against the receiver's pre-authorized allowance. The controller side gates the entrypoint with `when_not_paused`, caller auth, the single-flight reentrancy guard, market-active and flashloanable checks, and a fee capped at `MAX_FLASHLOAN_FEE_BPS` (500 bps). This avoids trusting token-reported amounts, which fee-on-transfer or rebasing tokens would break, at the cost of a few extra balance reads.

[Read ADR 0006](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0006-flash-loan-balance-snapshot.md)

## ADR 0007: Bad-Debt Socialization With Supply-Index Floor

**Status:** Accepted (dated 2026-05-05).

When a liquidated account keeps collateral too small for any rational liquidator to close out (`debt > collateral` and collateral at or below the `BAD_DEBT_USD_THRESHOLD` of 5 USD), the protocol socializes the uncollectable debt across that market's suppliers by reducing the pool's `supply_index_ray`, rather than leaving it on the books or pausing the market. Cleanup seizes both sides of the account. Deposit seizures add to pool revenue; borrow seizures move the index down by a capped reduction factor, and the index write floors at `SUPPLY_INDEX_FLOOR_RAW` so scaled-balance reconstruction and revenue accrual never divide by zero. Cleanup emits `CleanBadDebtEvent` plus a market-state snapshot, and a permissionless `clean_bad_debt` entrypoint handles accounts outside a live liquidation — anyone can call it, but it only ever crystallizes an already-realized loss, never manufactures one. Accepted costs: suppliers carry socialized loss (which user-facing disclosure must state), and a severe single-step index drop has no dedicated event, so operators detect it from the state snapshot.

[Read ADR 0007](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0007-bad-debt-socialization-with-index-floor.md)

## ADR 0009: Mainnet Launch Hardening and Operational Control

**Status:** Accepted (dated 2026-05-06, revised 2026-06-30).

Mainnet launch runs through a hardening gate and a capped rollout rather than deployment smoke tests alone. The protocol stays paused for public access until the launch gates pass for the target commit and addresses: audit findings closed or formally deferred, the verification acceptance matrix run, a 14-day testnet soak with no unresolved P0/P1 incidents or drift, governance deployed and owning the controller with the mainnet timelock delay set (`TIMELOCK_MIN_DELAY_LEDGERS = 34,560`), `PROPOSER`/`EXECUTOR`/`CANCELLER` duties assigned (a delegated `EXECUTOR` and `CANCELLER` must not be the same address), live monitoring, a completed pause drill, and keeper configuration covering every launched `HubAssetKey`. Initial exposure stays small through off-chain USD caps — protocol TVL capped at $250,000, protocol borrow at $100,000, per-market supply at $100,000, per-market borrow at $50,000 — backed on-chain by per-spoke-asset `supply_cap`/`borrow_cap` enforcement, and grows only after 7-day incident-free observation windows. Authority follows responsibility boundaries: the governance owner must be a multisig or multi-party custody setup, the deployer key must not retain authority, and no single hot key holds all roles. Emergency pause stays immediate while non-emergency changes wait the timelock.

[Read ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md)

## ADR 0010: Governance Timelock for Protocol Admin

**Status:** Accepted (dated 2026-06-13, revised 2026-07-02).

Governance embeds the OpenZeppelin `stellar-governance` timelock storage and state machine and exposes scheduling through one typed entrypoint, `propose(proposer, op: AdminOperation, salt) -> operation_id`, backed by a closed `AdminOperation` enum — not a generic scheduler that would take an arbitrary target/function/args triple from the caller. `resolve_op` validates each variant's typed arguments inline (risk bounds, cap bounds, live oracle probes, and so on) before scheduling. Soroban prohibits generic self-reentry, so two execution paths exist after an operation goes `Ready`: `execute(executor, target, function, args, predecessor, salt)` runs controller-targeted operations by cross-contract call, and `execute_self(executor, op, salt)` applies governance-self operations (upgrade, delay update, role grant/revoke, ownership-transfer initiation) inline. Every operation resolves to a `DelayTier`: `Standard` schedules at the current minimum delay, and `Sensitive` — code upgrades and ownership-transfer initiation — schedules at the greater of the minimum delay and a `TIMELOCK_SENSITIVE_MIN_DELAY_LEDGERS` floor of 120,960 ledgers (about 7 days). The mainnet minimum delay is `TIMELOCK_MIN_DELAY_LEDGERS = 34,560` (about 48 hours), `update_delay` is monotonic so no one can shorten it, delay updates are capped at `TIMELOCK_MAX_DELAY_LEDGERS = 241,920` (about 14 days), and ready operations expire after a `TIMELOCK_OPERATION_GRACE_LEDGERS` grace window of 120,960 ledgers. The immediate owner-gated surface stays small: one-time controller bootstrap, emergency pause and unpause, ownership acceptance, and read-only views. Governance roles are `PROPOSER`, `EXECUTOR`, `CANCELLER`, and `ORACLE`; a delegated `EXECUTOR` and `CANCELLER` must be different accounts, though the owner may hold both for recovery. The controller itself defines no roles — `ORACLE` lives only on governance, and in production it gates nothing beyond the test-only immediate forwarders excluded from the release build. This is the second revision of the design: the original 2026-06-13 version exposed one typed `propose_*` function per admin action across `forward.rs`/`self_timelock.rs`; the 2026-07-02 revision collapsed that into the single `propose`/`execute_self` entrypoints above once the per-function boilerplate started growing linearly with every new admin operation.

[Read ADR 0010](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0010-governance-timelock-for-controller-admin.md)

## ADR 0011: Pause and Freeze Matrix

**Status:** Accepted (dated 2026-07-02).

The protocol runs three independent halt controls, each scoped to a different incident: a protocol-wide solvency scare needs a different switch than an oracle incident on one asset, which needs a different switch than a single-market wind-down. Layer 1 is the global controller pause (`#[when_not_paused]`), which blocks risk-increasing and index-mutating entrypoints — `supply`, `borrow`, the strategies, `flash_loan`, `update_indexes`, `claim_revenue`, `add_rewards`, `update_account_threshold` — but never `withdraw`, `repay`, `liquidate`, or `clean_bad_debt`; the controller deploys paused, and `upgrade` re-pauses before swapping code. Layer 2 is the per-spoke-asset `paused` flag, which blocks supply, borrow, withdraw, and repay for that spoke's listing, including exits — the strongest available intervention short of a global halt. Layer 3 is the per-spoke-asset `frozen` flag, which blocks only new supply and borrow, winding a listing down without trapping existing users. Both flags travel on every `add_asset_to_spoke`/`edit_asset_in_spoke` call and ride the same governance timelock as the rest of the listing edit. Liquidation and bad-debt cleanup are never blocked by any layer, preserving the solvency defense through every incident mode. The global pause is deliberately not an oracle killswitch: `withdraw` with debt and `liquidate` still read oracles while globally paused, so the correct tool for an oracle incident on one asset is the per-spoke `paused` flag, not the global pause. There is no admin op that removes an asset's oracle entry outright — that would brick every live position referencing it.

[Read ADR 0011](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0011-pause-and-freeze-matrix.md)

## ADR 0012: Per-Spoke Liquidation Curve

**Status:** Accepted (dated 2026-07-08).

A flat per-asset `liquidation_bonus_bps` is miscalibrated at both ends: a barely-underwater account pays the full bonus even though closing it out is low-risk, while a deeply-underwater account offers no extra incentive exactly when liquidator urgency matters most for avoiding bad debt. Each spoke now carries a three-parameter liquidation curve, stamped with defaults at spoke creation: `liquidation_target_hf_wad` is the health factor a liquidation restores the account to (default 1.02 WAD; a requested repayment above the ideal amount is capped), `hf_for_max_bonus_wad` is the health factor at or below which the maximum bonus applies (default target / 2 = 0.51 WAD), and `liquidation_bonus_factor_bps` scales the bonus increment between the base and the max bonus (default `10_000`, or 1.0x, which reproduces the pre-curve behavior exactly). At runtime the bonus scale is linear in health-factor depth, clamped to `[0, 1]`, and the resulting increment above the asset's base bonus is weighted by the bonus factor; the existing per-asset seizure ceiling still bounds the realized bonus. Curve changes ride the timelock as `AdminOperation::SetSpokeLiquidationCurve`. Default parameters ship behavior-preserving, so the change needed no economic migration; going forward, liquidator tooling must read the spoke's curve to predict proceeds rather than assume a flat bonus.

[Read ADR 0012](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0012-per-spoke-liquidation-curve.md)

## See also

- [[Governance and Timelock]]
- [[Oracle System]]
- [[Security]]
- [[Protocol Invariants]]
