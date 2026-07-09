# Flash Loans and Strategies

How the controller settles uncollateralized flash loans and aggregator-routed strategies without trusting amounts reported by external code.

The protocol adds two capital-efficiency layers on top of the core lending primitives. A **flash loan** lends pool liquidity with no collateral, provided the borrower repays principal plus fee in the same transaction. A **strategy** composes the core primitives (`borrow`, `supply`, `withdraw`, `repay`) with an external swap in one transaction to open leverage or rebalance a position. Both rest on one idea: the protocol trusts only token balances it observes itself, never numbers reported by a receiver or router.

Primary sources:
- ADR 0006: [`architecture/decisions/0006-flash-loan-balance-snapshot.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0006-flash-loan-balance-snapshot.md)
- ADR 0005: [`architecture/decisions/0005-strategy-aggregator-output-validated-by-balance-delta.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0005-strategy-aggregator-output-validated-by-balance-delta.md)
- [`SCF_BUILD_ARCHITECTURE.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md) §11

## Flash loans

The borrower receives funds, runs arbitrary logic in a callback, and repays before the transaction ends. A missing repayment reverts the whole transaction, so the pool keeps custody of its funds.

### Entry point and controller guards

The entry point is `flash_loan(caller, asset, amount, receiver, data)` in [`contracts/controller/src/strategies/flash_loan.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/strategies/flash_loan.rs); `asset` is a `HubAssetKey` (`hub_id` plus token address), since a token can be listed under more than one hub. The orchestration runs in `process_flash_loan`. Before funds move, the controller checks:

| Guard | Effect |
|---|---|
| `#[when_not_paused]` | rejects when the protocol is paused |
| `caller.require_auth()` | authorizes the initiator |
| `require_not_flash_loaning()` | rejects re-entry (`FlashLoanError::FlashLoanOngoing`); the single-flight guard shared with strategies |
| `require_positive_amount(amount)` | rejects non-positive amounts |
| `require_hub_active(hub_id)` | rejects an inactive or unknown hub |
| `require_market_active(asset)` | rejects a `(hub, asset)` pair with no oracle configured |
| `is_flashloanable` (from the pool's synced market params) | rejects markets with flash loans disabled (`FlashLoanError::FlashloanNotEnabled`) |
| `require_wasm_receiver(receiver)` | rejects receivers that are not deployed Wasm contracts |

The fee comes from the market's `flashloan_fee` via `flash_loan_fee_on`, which floors a positive-rate dust fee up to 1 unit. The fee rate is capped at listing time by `MAX_FLASHLOAN_FEE_BPS = 500` bps (`CollateralError::InvalidBorrowParams` if exceeded). The controller runs the pool call inside a flash-loan guard scope (`FlashLoanOngoing = true` for the call window, cleared on exit) and emits `FlashLoanEvent` afterward.

### Settlement by balance snapshot (ADR 0006)

The pool proves repayment, not the controller. `flash_loan` in [`contracts/pool/src/lib.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/lib.rs) is `#[only_owner]` (controller-only) and settles against its own observed balance:

1. Validate `amount` and `fee`.
2. Sync interest (`load_synced_cache`), then `require_reserves(amount)` (`CollateralError::InsufficientLiquidity`).
3. Re-check the receiver is a deployed Wasm contract.
4. Snapshot `pre_balance = token.balance(pool)`. Derive `expected_after_payout = pre_balance - amount` and `expected_after_repay = pre_balance + fee`.
5. Transfer `amount` to the receiver, then assert the balance equals `expected_after_payout` before the callback (`InvalidFlashloanRepay`).
6. Invoke `execute_flash_loan(initiator, asset, amount, fee, pool, data)` on the receiver. `data` is opaque to the controller and pool.
7. Assert the balance equals `expected_after_payout` again. The callback must not change the pool's balance before settlement.
8. Verify the receiver authorized at least `amount + fee`, self-authorize the pool's `transfer_from` spender leg, then `transfer_from(spender=pool, from=receiver, to=pool, amount + fee)`.
9. Assert `balance_after == expected_after_repay`, else revert (`InvalidFlashloanRepay`).
10. Record the fee as protocol revenue, add it to the market's `cash`, and persist asset state.

The repayment invariant ([[Protocol Invariants]] §2.5):

```text
pool_balance_after >= pool_balance_before + fee
```

```mermaid
sequenceDiagram
    autonumber
    actor I as Initiator
    participant C as Controller
    participant P as Pool
    participant RC as Receiver
    participant T as Token
    I->>C: flash_loan(caller, asset, amount, receiver, data)
    C->>C: require_auth, active hub + market, is_flashloanable, set FlashLoanOngoing
    C->>P: flash_loan(hub_asset, initiator, receiver, amount, fee, data)
    P->>P: sync interest, snapshot pre_balance
    P->>T: transfer pool to receiver
    P->>P: assert balance == pre_balance - amount
    P->>RC: execute_flash_loan(initiator, asset, amount, fee, pool, data)
    RC->>RC: arbitrary logic, authorize pool repayment pull
    P->>T: transfer_from receiver to pool (amount + fee)
    P->>P: assert balance == pre_balance + fee, record fee as revenue
    C->>C: clear FlashLoanOngoing, emit FlashLoanEvent
```

### Why a snapshot rather than internal bookkeeping

Two Soroban traits shape the design. The transaction is a single host invocation, so any panic reverts the envelope. Authorization is explicit per `require_auth` and scoped to the invocation tree, so the receiver pre-authorizes the pool's pull during the callback instead of holding a standing allowance.

EVM flash-loan designs track an internal balance and check it back at the end. ADR 0006 rejects that because it requires trusting the token contract's reported `transfer` amounts; a fee-on-transfer or rebasing token would break the invariant. The ADR also rejects:

- **Receiver returns repayment as a callback return value.** Trusting a return value from arbitrary user code as the settlement signal collapses the threat model.
- **Persistent token allowance for the pool.** It does not fit Soroban's per-invocation auth model and leaves a standing approval surface.
- **No reentrancy guard, rely on per-call auth.** The `FlashLoanOngoing` flag adds defense in depth and also protects strategy and router calls.

The pool's own balance is the one number the receiver cannot misreport. The cost is a few extra `token.balance` reads and a required receiver ABI.

The pool tracks normal borrowable liquidity through an internal `cash` counter. Live token balances feed the flash-loan settlement check, not ordinary borrow or withdraw availability ([`SCF_BUILD_ARCHITECTURE.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md) §4.3).

### Receiver ABI

A receiver implements:

```text
execute_flash_loan(initiator: Address, asset: Address, amount: i128, fee: i128, pool: Address, data: Bytes)
```

Inside the callback it pre-authorizes the pool to pull `amount + fee` from its own balance. `data` stays opaque end to end; the receiver decodes it for its own logic.

## Strategies

Four strategy flows live in [`contracts/controller/src/strategies/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/contracts/controller/src/strategies):

| Strategy | Signature (abbreviated) | Effect |
|---|---|---|
| `multiply` | `multiply(caller, account_id, spoke_id, collateral, debt_to_flash_loan, debt, mode, swap, initial_payment, convert_swap)` | levered long: borrow, swap, supply |
| `swap_debt` | `swap_debt(caller, account_id, existing_debt, amount, new_debt, swap)` | move debt from one asset to another |
| `swap_collateral` | `swap_collateral(caller, account_id, current, amount, new, swap)` | move collateral from one asset to another |
| `repay_debt_with_collateral` | `repay_debt_with_collateral(caller, account_id, collateral, collateral_amount, debt, swap, close_position)` | withdraw collateral, swap, repay debt |

Every asset argument (`collateral`, `debt`, `existing_debt`, `new_debt`, `current`, `new`) is a `HubAssetKey`, not a bare token address. `multiply` additionally takes the `spoke_id` the new or existing position opens on.

Each requires account-owner authorization and runs the same market, oracle, spoke, cap, and health checks as the underlying flows. The levered pipeline:

```text
auth -> flash guard -> account -> cache -> [preflight] -> prefetch ->
mutate (borrow/withdraw/swap/deposit/repay) -> strategy_finalize
```

Solvency gates run at `strategy_finalize` (`require_post_pool_risk_gates`, then `finalize_position_flow`). A flow that opens debt must not return between the borrow step and finalize.

### The opaque-bytes aggregator model

Swap routing goes to an external aggregator router through `aggregator::AggregatorClient::execute_strategy(sender, total_in, swap_xdr)`. The payload, `StrategySwap` (see [`common/src/types/aggregator.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/common/src/types/aggregator.rs)), is opaque `Bytes` built off-chain and decoded by the router. The aggregator owns endpoint-token validation, slippage, referrals, and route execution. The controller decodes none of it: no paths, hops, pools, venues, splits, endpoint tokens, slippage floor, or referral id.

The aggregator itself (also in this repo, at [`contracts/aggregator/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/contracts/aggregator), but a separate contract and trust boundary from the controller) applies the same distrust one layer down: `dispatch_hop` measures each venue's real input/output balance delta rather than trusting the venue's return value, and reverts (`Error::ZeroOutput`, `Error::InvalidAmount`) on a zero-output or overspent hop. Route pools are untrusted; venue return values are advisory only.

### Output validation by balance delta (ADR 0005)

The controller measures what crossed the router boundary instead of trusting router-reported amounts. The flow lives in `swap_tokens` in [`contracts/controller/src/strategies/swap/mod.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src/strategies/swap/mod.rs):

1. **Validate** (`validate_strategy_swap`): `amount_in > 0` (`AmountMustBePositive`) and swap bytes non-empty (`InvalidPayments`). `amount_in` is the strategy's measured leg delta (the withdrawn or borrowed amount) bound to `execute_strategy.total_in`, not a value decoded from the payload. `token_in` and `token_out` are the assets the lending flow selected.
2. **Snapshot** (`snapshot_swap_balances`): record the controller's own balances of both tokens.
3. **Bind and call**: force `sender` to the controller and `total_in` to the committed input, forward the opaque bytes unchanged, and pre-authorize one input-token pull from the controller (`pre_authorize_router_pull`).
4. **Check input** (`verify_router_input_spend`): reject input spend above the committed `amount_in`. Underspend stays on the controller and is refunded (`refund_router_underspend`).
5. **Check output** (`verify_router_output`): reject when the output-token delta is not positive.

Both delta-check rejections surface as `GenericError::InternalError`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Account owner
    participant C as Controller
    participant P as Pool
    participant R as Aggregator router
    participant T as Tokens
    U->>C: strategy call with StrategySwap
    C->>C: require_auth, owner match, validate mode + market rules
    C->>P: initial borrow / withdraw leg
    P-->>C: actual amount (= amount_in), updated index
    C->>C: validate_strategy_swap
    C->>T: snapshot input + output balances
    C->>C: authorize router pull (total_in)
    C->>R: execute_strategy(sender, total_in, swap_xdr)
    R->>T: route via venues
    C->>T: read post-route balances
    C->>C: input spend <= total_in (refund underspend), output delta > 0
    C->>P: final supply / repay leg
    C->>C: post-flow health check, persist account sides
```

### Why balance deltas

ADR 0005 defends two failure modes without trusting the router's bookkeeping. If the router pulls more input than committed, `verify_router_input_spend` reverts. If the router returns no output, the wrong token, or a misreported amount, `verify_router_output` reverts because the controller credits only the output-token balance it gained.

Rejected alternatives:

- **Trust router-reported amounts.** A router bug or future ABI drift could misreport. A balance delta is a check the router cannot lie about.
- **Per-hop on-chain validation.** This duplicates the router's job; the controller needs only the aggregate input and output deltas.
- **Quote-driven `amount_in` from off-chain.** The controller uses its own withdrawal or borrow delta, so off-chain quote drift cannot affect input authorization. Slippage stays the aggregator payload's responsibility.

Strategy entry points share the risk model of `supply`, `borrow`, and `repay`: they trust a measured token delta, not router bookkeeping. The cost is four `token.balance` reads per swap (both sides before and after); a `multiply` with a cross-token initial payment runs two swaps and doubles this.

### Reentrancy guard

The router call runs inside the flash-loan single-flight guard. `call_router_with_reentrancy_guard` sets `FlashLoanOngoing` for the call and clears it only when it was not already set (`previously_set`), so a swap nested in an outer flash-loan flow keeps the guard live. Every position, strategy, and router flow calls `require_not_flash_loaning` on entry, so a controller mutation entered from a malicious router callback reverts with `FlashLoanError::FlashLoanOngoing`. Governance and controller admin entry points, plus the owner-authenticated `renew_account` TTL entry point, sit outside this guard.

## DeFindex strategy contract

[`contracts/defindex-strategy/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/contracts/defindex-strategy) is an integrator-side adapter that lets a DeFindex vault deposit into and withdraw from a lending market through the controller, exposing the DeFindex strategy ABI (`deposit`, `withdraw`, `harvest`, `balance`, `asset`). It lives outside the controller.

Facts from [`contracts/defindex-strategy/src/lib.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/defindex-strategy/src/lib.rs):

- One WASM is deployed per underlying asset, hub, and spoke. Each vault (`from`) maps to one controller `account_id` stored in `DataKey::VaultAccount(Address)` (`0` means none); vaults do not share positions.
- `__constructor(asset, init_args=[controller, hub_id, spoke_id])` checks the `(hub_id, asset)` market is listed (`get_market_index` reverts otherwise) and caches `{hub_id, spoke_id, asset, controller, pool}`.
- `deposit` transfers tokens in, resolves and clears any stale vault account, authorizes the strategy-to-pool transfer, and calls `controller.supply(..., spoke_id, ...)` to open or add to a position on the cached spoke. Balances read back through `collateral_amount_for_token`.
- `withdraw` maps a full exit (`amount == balance()`) to the controller withdraw-all sentinel `0`; removed accounts report `0` collateral.
- `harvest` publishes a DeFindex-compatible 12-decimal `price_per_share` derived from the market supply index (`supply_index_ray / RAY_PER_PPS`) and moves no funds.

A real auth-ordering bug (fix d49f319) shaped the deposit order. `deposit` resolves the vault account before authorizing the pool transfer, because `authorize_as_current_contract` covers only the next sub-invocation. `prepare_vault_account_for_supply` may cross-call `controller.account_exists`; running that after the authorization consumes the auth entry and leaves the `supply` transfer unauthorized (`Error(Auth, InvalidAction)`) on a re-deposit after a full-withdraw close. The order is: resolve, authorize, supply.

## Flash-loan receiver contract

[`contracts/flash-loan-receiver/`](https://github.com/XOXNO/rs-lending-xlm/tree/main/contracts/flash-loan-receiver) is a test-only receiver for protocol smoke tests and serves as the reference for the receiver ABI. It implements `execute_flash_loan(...)` and branches on a `FlashLoanMode` decoded from `data`:

| Mode | Exercises |
|---|---|
| `Success` | authorize and `approve` the pool to pull `amount + fee` (happy path) |
| `NoRepay` | do nothing; the pool's post-repay balance check reverts |
| `UnderRepay` | approve `total - 1`; settlement reverts on the shortfall |
| `ReenterPoolFlashLoan` | call `pool.flash_loan` again; blocked by the reentry rule |
| `ReenterControllerSupply` | call `controller.supply` mid-callback; blocked by `require_not_flash_loaning` |
| `Panic` | panic in the callback; the transaction reverts |

The `Success` path shows the receiver pattern: build an `InvokerContractAuthEntry` for the token `approve`, call `authorize_as_current_contract`, then `approve(current_contract, pool, amount + fee, expiration_ledger)`. The negative modes prove the pool's snapshot checks and the controller's reentrancy guard fire as designed.

## See also

- [[Protocol Invariants]]
- [[Central Pool]]
- [[Controller]]
- [[Architecture Decisions]]
