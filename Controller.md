# Controller

The single user-facing contract: its responsibilities, entrypoint groups, oracle validation, and the owner-gated boundary to the central pool.

The controller owns account state, hub/spoke market configuration, oracle resolution, risk checks, liquidation, strategy orchestration, flash-loan orchestration, and pause state. Governance owns the controller; the controller owns the central pool.

Source: [contracts/controller/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src). Most of the external ABI is mirrored in the `ControllerInterface` trait ([interfaces/controller/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/controller/src/lib.rs)) and the admin-forwarding `ControllerAdmin` trait ([interfaces/controller/src/admin.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/controller/src/admin.rs)); a handful of permissionless entrypoints (`claim_revenue`, `add_rewards`, `clean_bad_debt`, `update_account_threshold`) live only in the controller crate itself.

## Responsibilities

The controller holds account risk and oracle policy:

- Accounts: creating accounts, matching ownership, delegation, and managing the position lifecycle across supply and borrow sides.
- Hub/spoke setup: creating hubs and spokes, listing assets on a hub-asset market, wiring oracle config, and configuring per-spoke risk parameters and caps.
- Risk checks: health-factor and LTV enforcement on every risk-increasing action.
- Oracle validation: resolving and gating prices before use.
- Liquidation: liquidating underwater accounts and cleaning bad debt.
- Flash loans: orchestrating pool-settled flash loans.
- Strategies: leveraged, swap, and Blend-migration flows routed through an opaque aggregator, validated by balance deltas.

State-dependent checks, storage writes, and event emission stay in the controller. Governance performs proposal-time input validation and timelock scheduling.

## Entrypoint groups

Names below come from the controller and interface crates. Signatures are omitted; read those crates for exact types.

### User position lifecycle

`supply`, `borrow`, `repay`, `withdraw`. Supplying takes a `spoke_id` and creates a new account when `account_id == 0`. Borrow and withdraw can send funds to an address other than `caller` while still crediting or debiting `account_id`. Withdraw returns the actual amount paid per deduped asset, and an amount of `0` closes a position at its floor-rounded value. Repay does not require account ownership.

### Delegation

`add_delegate` / `remove_delegate` let an account owner opt a delegate into acting on the account for owner-gated verbs. A delegate only has effect while it's also registered as an active position manager (`set_position_manager`, admin-only), so both the account owner and governance have to agree before a delegate can act.

### Liquidation and bad debt

`liquidate` requires the target's health factor below one and refunds payments above the close amount. `clean_bad_debt` is permissionless — anyone can call it to socialize an account's unrecoverable residual debt; `caller` is recorded only for accountability, not as a gate. Read helpers include `is_liquidatable`, `get_liquidation_estimate`, and `get_liquidation_collateral`. See [[Risk and Liquidations]].

### Leverage, swap, and migration strategies

`multiply` opens or adjusts a leveraged position; `swap_debt`, `swap_collateral`, and `repay_debt_with_collateral` rebalance an account. `migrate_from_blend` pulls an existing Blend V2 position (collateral, non-collateral supply, and debt) into the controller in one transaction at zero flash-loan fee, from a governance-approved Blend pool (`approve_blend_pool` / `revoke_blend_pool` / `is_blend_pool_approved`). Every strategy leg carries an opaque aggregator route as `Bytes`; the controller validates the result by checking the aggregator's real balance delta rather than trusting its return value. See [[Flash Loans and Strategies]].

### Flash loans

`flash_loan` runs a loan of one hub-asset through the central pool and a receiver contract. The pool enforces settlement by balance snapshot and post-repayment check. See [[Central Pool]] and [[Flash Loans and Strategies]].

### Revenue and market maintenance (permissionless)

`update_indexes` accrues interest for a batch of markets. `claim_revenue` sweeps protocol revenue to the configured accumulator. `add_rewards` injects external reward tokens into a market's supply index. `update_account_threshold` propagates a spoke's current risk params onto held positions, gated by a health-factor check so it can't push an account underwater. All four only need the caller to authorize themselves — no owner or role check — but revert while the contract is paused or mid-flash-loan.

### Views

The read-only surface covers health and value (`get_health_factor`, `get_total_collateral_usd`, `get_total_borrow_usd`, `get_ltv_collateral_usd`), per-asset amounts (`get_collateral_amount`, `get_borrow_amount`), account state (`get_account_positions`, `account_exists`, `get_account_attributes`), hub/spoke config (`get_spoke`, `get_spoke_asset`, `get_pool_address`), batch market data (`get_markets_detailed`, `get_market_indexes_detailed`, `get_market_index`), and integrator headroom views (`max_withdraw`, `max_supply`, `max_borrow`). The headroom views return `0` while the contract is paused, per their interface docs.

### Market listing and oracle setup (admin)

`approve_token` and `revoke_token` manage a single-use token allow-list. `create_liquidity_pool` creates a hub-asset market row in the central pool. `set_liquidity_pool_template`, `set_market_oracle_config`, and `set_oracle_tolerance` configure pricing. There's no emergency "disable oracle" switch — an oracle incident on one asset is contained instead through the per-spoke-asset `paused` flag (below), since removing an asset's oracle entry outright would brick every live position referencing it. See [[Oracle System]].

### Hub, spoke, and risk configuration (admin)

`create_hub` opens a new hub; one or more spokes attach to it. `add_spoke` / `remove_spoke` and `set_spoke_liquidation_curve` manage spokes. `add_asset_to_spoke` / `edit_asset_in_spoke` / `remove_asset_from_spoke` list and configure an asset's risk params (LTV, threshold, bonus, supply/borrow caps, an optional per-spoke oracle override) on one spoke. Each spoke listing also carries `paused` and `frozen` flags, and every edit must state them explicitly, so a routine parameter change can't accidentally clear an active one. `set_position_limits`, `set_min_borrow_collateral_usd`, `set_aggregator`, `set_accumulator`, and `set_position_manager` round out protocol-wide config. E-mode categories were removed; per-asset risk now lives entirely on the spoke listing.

### Pool lifecycle (admin)

`deploy_pool` deploys the central pool once. `upgrade_liquidity_pool_params` and `upgrade_pool` maintain it.

### Pause, ownership, upgrade, and TTL

`pause` and `unpause` are immediate owner actions, never timelocked, and gate only risk-increasing/index-mutating flows — `withdraw`, `repay`, `liquidate`, and `clean_bad_debt` stay live during a pause. `transfer_ownership` starts a two-step ownership change; `accept_ownership` completes it. `upgrade` swaps the controller WASM; `migrate` runs the post-upgrade hook. The per-account `renew_account` extends one account's storage TTL. Role management (`PROPOSER`/`EXECUTOR`/`CANCELLER`/`ORACLE`) lives on the governance contract, not the controller. See [[Governance and Timelock]].

Every admin entrypoint above is owner-gated, and the owner is the governance timelock contract. Governance schedules each change as a typed `AdminOperation` variant through one `propose` entrypoint rather than a dedicated function per operation.

## Oracle validation

Price integrity controls borrow capacity, liquidation, and bad-debt risk. The controller resolves a price through `token_price` ([contracts/controller/src/oracle/price.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/price.rs)), normalized to WAD. Each market's `MarketOracleConfig` selects an `OracleStrategy` over a primary source and an optional anchor source:

- A source is a Reflector source (`Spot` or `Twap(records)` read mode), a RedStone spot source, or a Xoxno spot source (the first-party adapter, RedStone wire shape).
- `OracleStrategy::Single` uses the primary source alone. Any source shape qualifies, spot included; the defense is the listing-time sanity band, capped at ±10% for `Single` markets (`SanityBandTooWideForSingleSource`).
- `OracleStrategy::PrimaryWithAnchor` reads both sources, requires them to come from different providers in production, and cross-checks them against the market's tolerance band: inside the band it returns the midpoint, outside it reverts (`UnsafePriceNotAllowed`). There is no permissive fallback.

Every resolved price also has to clear a per-market sanity range (`[min_sanity_price_wad, max_sanity_price_wad]`) and an unconditional clock-skew guard that rejects timestamps more than 60 seconds in the future.

Price resolution itself is fail-closed everywhere it runs — there's no separate strict/permissive policy switch. Instead, each flow either needs a price or it doesn't:

- `supply` and a debt-free `withdraw` never call the oracle.
- `borrow`, a debt-bearing `withdraw`, `liquidate`, `clean_bad_debt`, and any strategy leg that leaves the account with debt resolve every priced position through the fail-closed path.
- `repay` never prices anything, so it keeps working through an oracle outage.
- Price-resolving views use the same fail-closed path as mutations; a passing view isn't a guarantee a later mutation succeeds — a mutation re-checks state at its own ledger.

A spoke can also override the token-rooted oracle for one of its hub-assets (`SpokeAssetArgs.oracle_override`); when set, position pricing for that (spoke, hub-asset) pair reads the override config instead of the market default. See [[Oracle System]] for the full resolution flow.

## The controller-to-pool boundary

The controller never touches account custody directly. It calls the central pool over the typed `LiquidityPoolInterface` ([interfaces/pool/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/pool/src/lib.rs)). Each pool endpoint carries a hub-asset coordinate (hub id + asset) in its arguments, so one pool call processes a batch of market-scoped entries even when a user flow touches several assets or hubs.

Every pool mutating, maintenance, and upgrade endpoint is `#[only_owner]`, and the owner is the controller. The pool runs market-scoped accounting and token transfers for requests the controller authorizes. A typical flow:

```mermaid
flowchart LR
    Entry["Controller entrypoint"] --> Auth["require_auth + pause check"]
    Auth --> Load["Load AccountMeta + required position maps"]
    Load --> Plan["Aggregate batch + market/risk validation"]
    Plan --> Price["Resolve prices via cache"]
    Price --> Move["Move tokens (inbound transfer or outbound pool call)"]
    Move --> Sync["Pool global_sync + scaled accounting"]
    Sync --> HF["require_healthy_account on risk-increasing flows"]
    HF --> Persist["Persist touched account side, emit events"]
```

## See also

- [[Central Pool]]
- [[Architecture Overview]]
- [[Oracle System]]
- [[Risk and Liquidations]]
