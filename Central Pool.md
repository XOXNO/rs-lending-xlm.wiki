# Central Pool

The controller-owned liquidity contract: token custody, per-market indexes, reserves, protocol revenue, rate updates, and flash-loan settlement.

One central pool serves the whole protocol. It holds token custody for every listed asset and stores per-market accounting rows, keyed by hub id and asset. It runs market-scoped accounting and token transfers for requests the controller authorizes, and nothing else — it never calls an oracle, router, governance, or another pool, and it stores no account ownership, oracle configuration, or spoke/e-mode state.

Source: [contracts/pool/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/lib.rs), [contracts/pool/src/cache.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/cache.rs), [contracts/pool/src/interest.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/interest.rs), [contracts/pool/src/views.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src/views.rs). The ABI is the `LiquidityPoolInterface` trait ([interfaces/pool/src/lib.rs](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/pool/src/lib.rs)).

## Only the controller may call it

Every mutating, maintenance, and WASM-upgrade endpoint is gated by `#[only_owner]`, and the owner is the controller (set in `__constructor`). Users never reach pool state directly; liquidity accounting passes through controller risk and oracle checks first. The read-only view endpoints are ungated.

Each endpoint carries a hub-asset coordinate (`hub_id` + asset address) in its arguments, or inside each batch entry, so one pool call processes many market-scoped entries at once — including entries on different hubs.

## Asset-keyed custody and per-market accounting

Storage keys separate markets by `HubAssetKey` (hub id + asset), not by separate contracts. Each market is two persistent records:

| Key | Holds |
| --- | --- |
| `PoolKey::Params(hub_asset)` | `MarketParamsRaw`: interest-rate model parameters, reserve factor, flash-loan fee, asset id and decimals |
| `PoolKey::State(hub_asset)` | `PoolStateRaw`: `supplied`, `borrowed`, `revenue`, `supply_index`, `borrow_index`, `last_timestamp`, `cash` (all RAY-scaled except `last_timestamp`) |

`create_market(hub_id, params)` initializes both records once for the `(hub_id, params.asset_id)` pair, with fresh RAY indexes (`supply_index` and `borrow_index` both `RAY`) and zeroed totals.

## Per-market indexes and scaled balances

Positions are stored scaled against the market's supply or borrow index at RAY precision; actual amounts are reconstructed at read time. Interest accrues to every holder of a market by advancing one shared index, so accrual is O(1) per market row rather than a per-account sweep. Before every market mutation, the pool calls `interest::global_sync` to advance indexes to the current ledger time, then applies the change against the synced state.

The supply, borrow, withdraw, and repay endpoints accept input-ordered batches and return input-ordered scaled mutations:

- supply: the controller pre-transfers tokens, then the pool credits scaled shares and raises `cash` and `supplied`.
- borrow: the pool debits scaled debt, checks reserves and the max-utilization cap, lowers `cash`, and transfers tokens to the receiver. If a positive amount would round down to zero scaled debt shares at the current borrow index, the pool rejects it (`BorrowRoundsToZeroShares`) instead of debiting cash for debt that was never recorded.
- withdraw: the pool resolves the scaled withdrawal (full position at the sentinel), applies any liquidation fee, checks reserves and solvency, then transfers the net amount.
- repay: the pool applies the repayment against scaled debt and refunds any overpayment to the payer.

See [[Accounting and Numeric Domains]] for the RAY/WAD/token-native domains.

## Reserves and the cash invariant

The pool tracks available reserves with an internal `cash` field per market, not the live token balance. Outgoing transfers check against `cash` reserves (`cache::require_reserves`). Direct token donations to the pool cannot inflate borrowable liquidity; only accounted supply, repay, and reward flows move `cash`. The `get_reserves(hub_asset)` view returns this accounted `cash`, in asset decimals.

The pool reads live token balances for flash-loan settlement checks, never for normal borrowable-liquidity accounting.

## Protocol revenue

The pool records protocol revenue as a scaled supply claim (`revenue`) and updates the supply index, so revenue accrues alongside suppliers. Revenue comes from the reserve factor on borrow interest, from flash-loan fees, and from strategy fees. `claim_revenue` burns the claimable scaled revenue from the revenue and supplied totals, caps it by reserves, checks solvency, and transfers the amount to the owner (the controller). `add_rewards` injects external reward tokens by raising the supply index for existing suppliers, and reverts when there are no suppliers.

## Rate updates

`update_params` replaces a market's interest-rate model. It first syncs accrued interest at the old rate model, then verifies and applies the new model, so no interest is mis-attributed across the change. The pool also exposes rate and utilization views (`get_borrow_rate`, `get_deposit_rate`, `get_utilisation`) and sync views (`get_sync_data`, `get_bulk_indexes`) the controller uses to compute indexes without an extra round trip.

## Flash-loan settlement

`flash_loan` settles by balance snapshot. The pool checks reserves, requires a WASM receiver, takes a local token-balance snapshot, sends the loan amount, invokes the receiver's `execute_flash_loan` callback, pulls repayment via `transfer_from`, then asserts the post-repay balance equals pre-balance plus fee. Balance checks bracket the callback and the transfer, so repayment cannot use any token other than the loaned one, and the callback cannot retain funds. The pool records the fee as protocol revenue and adds it to `cash`. This matches Soroban's invocation-scoped authorization. The pool commits state before the external invoke (checks-effects-interactions). See [[Flash Loans and Strategies]].

## Strategies and seizing

- `create_strategy` opens strategy debt. The pool records the fee as protocol revenue before transfer, enforces the borrow cap and max-utilization on the full amount, and sends the net amount (`amount - fee`) to the receiver.
- `net_settle` nets a supply leg against a debt leg on the same hub-asset with zero token movement — settling the lesser of the requested amount, the supply balance, and the debt owed. The controller uses this in `repay_debt_with_collateral` to close debt straight out of collateral without round-tripping tokens.
- `seize_positions` removes a batch of seized liquidation or bad-debt positions; entries targeting the same hub-asset apply sequentially. For a debt position, the pool socializes residual debt by lowering the supply index, floored at `SUPPLY_INDEX_FLOOR_RAW`; for a deposit position, it moves the dust into revenue. The controller then clears the seized position from its account map. See [[Risk and Liquidations]].

## Maintenance and upgrade

`update_indexes(hub_asset)` syncs and persists a market's indexes and returns a snapshot. `upgrade(new_wasm_hash)` upgrades the pool WASM. Both are owner-gated. A pool WASM upgrade affects every market row at once, since storage keys separate market accounting rather than separate contract code.

## See also

- [[Controller]]
- [[Architecture Overview]]
- [[Flash Loans and Strategies]]
- [[Accounting and Numeric Domains]]
