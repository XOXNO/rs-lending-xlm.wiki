# Architecture Decisions

This page indexes the Architecture Decision Records (ADRs) that capture the load-bearing design choices in the XOXNO Lending protocol on Stellar Soroban.

Each ADR states the context that forced a decision, the decision itself, the alternatives weighed and rejected, the consequences (gains and accepted costs), and pointers to the implementing code. They hold the durable rationale behind the contracts. When a design looks surprising, the matching ADR explains why it is shaped that way. Several ADRs carry a `Revisions` section recording how a decision changed, so both the original choice and its current form stay on record.

The records live in [`architecture/decisions/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/architecture/decisions) and the directory [README](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/README.md) holds the canonical index.

Every ADR below is recorded with status **Accepted**. There is no ADR 0008; the numbering skips from 0007 to 0009.

## ADR 0001: Governance, Controller, and Central Pool Boundary

**Status:** Accepted (dated 2026-05-05, revised 2026-06-16; supersedes the original separate-pool topology).

The protocol uses a three-contract production topology. A **governance** contract owns the controller and schedules validated admin changes through a timelock. A **controller** contract is the user-facing risk authority: account state, market config, oracle resolution, risk checks, liquidation, strategy and flash-loan orchestration, roles, and pause. A single **central pool** owned by the controller holds custody and stores per-asset accounting rows keyed by storage (`PoolKey::Params(asset)`, `PoolKey::State(asset)`). Separating assets by storage key rather than by separate pool contracts lets one batched pool call process several asset-scoped entries while account risk and oracle policy stay centralized. The accepted cost: one pool address holds all listed balances, so a pool-code bug has wide custody impact.

[Read ADR 0001](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0001-controller-pool-ownership-boundary.md)

## ADR 0002: Per-Side Scaled-Balance Storage

**Status:** Accepted (dated 2026-05-05).

Positions store balances scaled against the market's supply or borrow index at RAY precision, and the contract reconstructs actual amounts at read time (`supply_actual = scaled_supply * supply_index / RAY`). Interest accrues to all holders by index motion through `interest::global_sync` instead of per-account writes, which keeps accrual at O(1) per market row. Account state splits into three keys, `AccountMeta`, `SupplyPositions`, and `BorrowPositions`, so a supply-only or repay-only flow mutates only the side it touches and skips Soroban storage cost on the untouched side. Accepted costs: reads need an index multiply, index updates need guards against degenerate states (see ADR 0007), and per-side maps need position limits to bound their size.

[Read ADR 0002](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0002-per-side-scaled-balance-storage.md)

## ADR 0003: Oracle Dual-Source Pricing With Tolerance Bands

**Status:** Accepted (dated 2026-05-05, revised 2026-06-02).

Each asset prices through up to two independent providers, Reflector (SEP-40) and RedStone (price-feed), composed as a `primary` source and an optional `anchor`, normalized to USD. A market picks an `OracleStrategy`. `PrimaryWithAnchor` reads both sources and cross-checks them against per-market tolerance bands: inside the tight `first` band it uses the safe (primary) price, inside the wider `last` band it uses the midpoint of the two prices, and beyond that band it reverts unless policy permits. `Single` uses one source with no cross-check. Production rules force an anchor pair to use different feeds and different providers (one Reflector, one RedStone) so a single provider's failure trips the deviation check instead of both prices sliding together, and they force a `Single` market to use a Reflector TWAP because naked-spot sources fail at listing. An unconditional clock-skew gate, per-source staleness bounds, and per-market sanity bounds backstop every read. The 2026-06-02 revision generalized the original fixed `ExchangeSource` topology to this `primary`/`anchor` model and added the cross-provider invariant, the sanity bounds, and the clock-skew gate.

[Read ADR 0003](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0003-oracle-dual-source-with-tolerance-bands.md)

## ADR 0004: Cache Permissiveness Policy for Oracle Failures

**Status:** Accepted (dated 2026-05-05).

When tolerance bands break or a feed goes stale, the protocol chooses its response per flow rather than per asset, and `OraclePolicy` (threaded through the `Cache`) holds that choice. Risk-increasing flows (borrow, withdraw-with-debt, multiply, swap-debt, threshold migration) and `Liquidation` fail closed: a missing, stale, or out-of-band source reverts rather than falling back to a single provider, so single-source prices never drive a borrow or a liquidation, even if one provider is removed while the other is manipulated. Risk-decreasing flows (supply more collateral, repay debt, debt-free withdraw, flash-loan, revenue claims) keep working under degraded pricing so a user can still save a position, and disabled markets stay repayable. The 2026-05-27 revision reversed liquidation's earlier deviation tolerance: liquidation now rejects out-of-band divergence and refuses to seize collateral at a price only one source corroborates.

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

When a liquidated account keeps collateral too small for any rational liquidator to close out (`debt > collateral` and collateral at or below the `BAD_DEBT_USD_THRESHOLD` of 5 USD), the protocol socializes the uncollectable debt across that market's suppliers by reducing the pool's `supply_index_ray`, rather than leaving it on the books or pausing the market. Cleanup seizes both sides of the account. Deposit seizures add to pool revenue; borrow seizures move the index down by a capped reduction factor, and the index write floors at `SUPPLY_INDEX_FLOOR_RAW` so scaled-balance reconstruction and revenue accrual never divide by zero. Cleanup emits `CleanBadDebtEvent` plus a market-state snapshot, and a keeper-only `clean_bad_debt` entrypoint handles accounts outside a live liquidation. Accepted costs: suppliers carry socialized loss (which user-facing disclosure must state), and a severe single-step index drop has no dedicated event, so operators detect it from the state snapshot.

[Read ADR 0007](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0007-bad-debt-socialization-with-index-floor.md)

## ADR 0009: Mainnet Launch Hardening and Operational Control

**Status:** Accepted (dated 2026-05-06, revised 2026-06-16; supersedes the original off-chain-notice launch policy).

Mainnet launch runs through a hardening gate and a capped rollout rather than deployment smoke tests alone. The protocol stays paused for public access until the launch gates pass for the target commit and addresses: audit findings closed or formally deferred, the verification acceptance matrix run, a 14-day testnet soak with no unresolved P0/P1 incidents or drift, governance deployed and owning the controller with the mainnet timelock delay set, separated governance and controller roles, live monitoring, and a completed pause drill. Initial exposure stays small through off-chain USD caps backed on-chain by per-asset `supply_cap` and `borrow_cap` enforcement, and it grows only after staged 7-day incident-free observation windows. Authority follows responsibility boundaries: the governance owner must be a multisig or multi-party custody setup, the deployer key must not retain authority, and no single hot key holds all roles. Emergency pause stays immediate while non-emergency changes wait the timelock.

[Read ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md)

## ADR 0010: Governance Timelock for Protocol Admin

**Status:** Accepted (dated 2026-06-13, revised 2026-06-16; supersedes ADR 0009's original off-chain-notice posture).

Governance embeds the OpenZeppelin `stellar-governance` timelock storage and state machine and exposes only typed scheduling entrypoints; the generic OZ scheduler stays private. Soroban prohibits generic self-reentry, so two execution paths exist. Typed `propose_*` functions schedule controller-targeted operations (proposer auth, `PROPOSER` role, input validation) that the generic `execute` later runs by cross-contract call. Typed `execute_*` entrypoints run governance-self operations (upgrade, delay update, role grants and revokes, ownership transfer) inline after the same state machine marks them ready. The mainnet delay is `TIMELOCK_MIN_DELAY_LEDGERS = 34,560` (about 48 hours), `update_delay` is monotonic so no one can shorten it, and ready operations expire after a grace window. The immediate owner-gated surface stays small: one-time controller bootstrap, emergency pause and unpause, ownership acceptance, and read-only views. The result gives users an enforced on-chain warning window while emergency pause stays instant.

[Read ADR 0010](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0010-governance-timelock-for-controller-admin.md)

## See also

- [[Governance and Timelock]]
- [[Oracle System]]
- [[Security]]
- [[Protocol Invariants]]
