# Controller

The single user-facing contract: its responsibilities, entrypoint groups, oracle validation, and the owner-gated boundary to the central pool.

The controller owns account state, market configuration, oracle resolution, risk checks, liquidation, strategy orchestration, flash-loan orchestration, controller roles, and pause state. Governance owns the controller; the controller owns the central pool.

Source: [contracts/controller/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src). The external ABI is the `ControllerInterface` trait ([interfaces/controller/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/controller/src/lib.rs)); the admin and forwarding ABI is the `ControllerAdmin` trait ([interfaces/controller/src/admin.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/controller/src/admin.rs)).

## Responsibilities

The controller holds account risk and oracle policy:

- Accounts: creating accounts, matching ownership, and managing the position lifecycle across supply and borrow sides.
- Market setup: listing assets, wiring oracle config, and configuring risk parameters, e-mode categories, caps, and position limits.
- Risk checks: health-factor and LTV enforcement on every risk-increasing action.
- Oracle validation: resolving and gating prices before use.
- Liquidation: liquidating underwater accounts and cleaning bad debt.
- Flash loans: orchestrating pool-settled flash loans.
- Strategies: leveraged and swap flows routed through an opaque aggregator, validated by balance deltas.

State-dependent checks, storage writes, and event emission stay in the controller. Governance performs proposal-time input validation and timelock scheduling.

## Entrypoint groups

Names below come from `ControllerInterface` and `ControllerAdmin`. Signatures are omitted; read the interface crate for exact types.

### User position lifecycle

`supply`, `borrow`, `repay`, `withdraw`. Supplying with `account_id == 0` creates a new account. Withdraw returns the actual amount paid per deduped asset, and an amount of `0` closes a position at its floor-rounded value. Repay does not require account ownership.

### Liquidation and bad debt

`liquidate` refunds payments above the close amount. The keeper-gated `clean_bad_debt` clears unrecoverable residual debt. Read helpers include `can_be_liquidated`, `liquidation_estimations_detailed`, and `liquidation_collateral_available`. See [[Risk and Liquidations]].

### Leverage and swap strategies

`multiply` opens or adjusts a leveraged position; `swap_debt`, `swap_collateral`, and `repay_debt_with_collateral` rebalance an account. Each carries an opaque aggregator route as `Bytes`. The controller validates aggregator output by balance-delta checks rather than trusting the router's return. See [[Flash Loans and Strategies]].

### Flash loans

`flash_loan` runs a loan of one asset through the central pool and a receiver contract. The pool enforces settlement by balance snapshot and post-repayment check. See [[Central Pool]] and [[Flash Loans and Strategies]].

### Views

The read-only surface covers health and value (`health_factor`, `total_collateral_in_usd`, `total_borrow_in_usd`, `ltv_collateral_in_usd`), per-asset amounts (`collateral_amount_for_token`, `borrow_amount_for_token`), account state (`get_account_positions`, `account_exists`, `get_account_attributes`), market and e-mode config (`get_market_config`, `get_e_mode_category`, `get_pool_address`), batch market data (`get_all_markets_detailed`, `get_all_market_indexes_detailed`, `get_market_index`), and integrator headroom views (`max_withdraw`, `max_supply`, `max_borrow`). Views return `0` while paused, per the interface docs.

### Market listing and oracle setup (admin)

`approve_token` and `revoke_token` manage a single-use token allow-list. `create_liquidity_pool` creates an asset market row in the central pool. `set_liquidity_pool_template`, `set_market_oracle_config`, `set_oracle_tolerance`, and the emergency `disable_token_oracle` configure pricing. A market becomes usable only after governance schedules and executes its oracle configuration. See [[Oracle System]].

### Risk and protocol configuration (admin)

`edit_asset_config`, `set_position_limits`, `set_min_borrow_collateral_usd`, the e-mode category family (`add_e_mode_category`, `edit_e_mode_category`, `remove_e_mode_category`, plus the per-asset e-mode membership setters), `set_aggregator`, and `set_accumulator`.

### Pool lifecycle and revenue (admin)

`deploy_pool` deploys the central pool once. `upgrade_liquidity_pool_params` and `upgrade_pool` maintain it. `claim_revenue` and `add_rewards` move protocol revenue and rewards.

### Roles, ownership, upgrade, and TTL

`pause` and `unpause`, `grant_role` and `revoke_role`, `transfer_ownership` and `accept_ownership`, `upgrade`, `migrate`, and the per-account `renew_account` TTL keepalive. See [[Governance and Timelock]].

## Oracle validation

Price integrity controls borrow capacity, liquidation, and bad-debt risk. The controller resolves a price through `token_price` ([contracts/controller/src/oracle/price.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/oracle/price.rs)), normalized to WAD. Each market's `MarketOracleConfig` selects an `OracleStrategy` over a primary source and an optional anchor source:

- A source is a Reflector source (`Spot` or `Twap(records)` read mode) or a RedStone spot source.
- `OracleStrategy::Single` uses the primary source without an anchor.
- `OracleStrategy::PrimaryWithAnchor` reads primary plus anchor, applies tolerance-band checks between them, and allows policy-gated fallback to the primary.

Five oracle policies set how permissive resolution is, by the intent of the calling flow:

| Policy | Allowances | Used by |
| --- | --- | --- |
| RiskIncreasing | All five denied | `borrow`, risky strategy paths, debt-backed `withdraw` / `swap_collateral` / `update_account_threshold` |
| Liquidation | All five denied (kept distinct for auditing) | `liquidate` |
| RiskDecreasing | Stale source, unsafe deviation, missing-TWAP fallback, sanity-band violation allowed; disabled markets stay blocked | `supply`, `flash_loan`, `update_indexes`, `claim_revenue`, `add_rewards`, debt-free `withdraw` / `swap_collateral` |
| Repay | All five allowed (reaches disabled markets) | `repay` |
| View | All five allowed | Read-only entrypoints |

The five allowances are disabled-market pricing, stale source, unsafe deviation, degraded dual-source resolution, and sanity-band violation. The future-timestamp guard is unconditional and applies in every mode. See [[Oracle System]] for the resolution flow.

## The controller-to-pool boundary

The controller never touches account custody directly. It calls the central pool over the typed `LiquidityPoolInterface` ([interfaces/pool/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/pool/src/lib.rs)). Each pool endpoint carries the market asset in its arguments, so one pool call processes a batch of asset-scoped entries even when a user flow touches several assets.

Every pool mutating, maintenance, and upgrade endpoint is `#[only_owner]`, and the owner is the controller. The pool runs asset-scoped accounting and token transfers for requests the controller authorizes. A typical flow:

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
