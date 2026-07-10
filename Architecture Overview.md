# Architecture Overview

How XOXNO Lending is split across three contracts, who calls what, and where the ownership boundaries sit.

XOXNO Lending is a multi-asset lending protocol for Stellar Soroban. It runs on three production contracts with a strict ownership chain: governance owns the controller, and the controller owns one central pool. Each contract has one job, and each boundary between them is enforced in code.

> The protocol is pre-audit. Treat the contracts as unaudited until a published report says otherwise.

## Three contracts, three jobs

A monolithic lending contract would mix protocol administration, account risk, and token custody into one upgrade surface and one state machine. XOXNO Lending splits those concerns:

| Contract | Owns | Source |
| --- | --- | --- |
| Governance | Admin input validation, timelock scheduling, immediate pause | [contracts/governance/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src) |
| Controller | Account state, spoke configuration, oracle policy, risk checks, liquidation, flash loans, strategies | [contracts/controller/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src) |
| Central pool | Token custody, per-market accounting, indexes, reserves, revenue, rate updates | [contracts/pool/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src) |

Markets are keyed by `HubAssetKey { hub_id, asset }`, not by separate pool contracts. The `hub_id` lets the same token be listed as an independent market on more than one hub, each with its own indexes, cash, debt, and bad-debt socialization; the deployed config currently lists only `hub_id = 1`. Storage keys carry this: `PoolKey::Params(HubAssetKey)` holds a market's interest-rate model, and `PoolKey::State(HubAssetKey)` holds its indexes and totals. One pool call can process a batch that touches several hub-asset markets while keeping each market's accounting row independent.

## Hubs and spokes

A hub-asset market is one accounting unit. Risk configuration is separate: every account belongs to a spoke (`spoke_id >= 1`). Each spoke keeps its own `SpokeAsset(spoke_id, HubAssetKey)` row with the account-facing risk terms for that market — LTV, liquidation threshold, supply and borrow caps, and `paused`/`frozen` flags — plus a spoke-wide liquidation bonus curve on the spoke's own config. This lets two spokes offer the same underlying hub-asset market under different risk terms, or wind one spoke's listing down without touching the market itself. See [ADR 0011](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0011-pause-and-freeze-matrix.md) and [ADR 0012](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0012-per-spoke-liquidation-curve.md).

## System topology

```mermaid
flowchart TB
    User["User / integrator"]
    GovOwner["Governance owner"]
    Proposer["PROPOSER role"]
    Executor["EXECUTOR role"]
    Canceller["CANCELLER role"]
    Keeper["Keeper (permissionless)"]
    RevenueCaller["Revenue caller (permissionless)"]

    subgraph Protocol["Protocol contracts"]
        Governance["Governance"]
        Controller["Controller"]
        Pool["Central pool<br/>hub+asset-keyed markets"]
    end

    subgraph External["External contracts"]
        Token["SAC / SEP-41 token contracts"]
        Reflector["Reflector oracle contracts"]
        RedStone["RedStone price-feed contracts"]
        XoxnoOracle["XOXNO oracle adapter (first-party)"]
        Router["Aggregator router"]
        Accumulator["Revenue accumulator"]
    end

    User -->|"supply, borrow, repay, withdraw, liquidate, flash_loan, strategies"| Controller
    GovOwner -->|"deploy controller, pause, unpause, ownership"| Governance
    Proposer -->|"propose(op)"| Governance
    Executor -->|"execute / execute_self ready ops"| Governance
    Canceller -->|"cancel pending ops"| Governance
    Governance ==>|"timelocked owner calls"| Controller
    Keeper -->|"update_indexes, update_account_threshold, clean_bad_debt, TTL renewal"| Controller
    RevenueCaller -->|"claim_revenue, add_rewards"| Controller

    Controller ==>|"owner-gated calls"| Pool

    Controller --> Reflector
    Controller --> RedStone
    Controller --> XoxnoOracle
    Controller --> Router
    Controller --> Token
    Pool --> Token
    Controller --> Accumulator
```

## Who calls what

The call graph runs one direction:

- Users, liquidators, and integrators call the controller for `supply`, `borrow`, `repay`, `withdraw`, `liquidate`, `flash_loan`, and the leverage strategies (`multiply`, `swap_debt`, `swap_collateral`, `repay_debt_with_collateral`).
- Governance owns the controller. A single `propose(proposer, op, salt)` entrypoint schedules any admin change as a typed `AdminOperation`; it runs only after the timelock delay, through `execute` for controller-targeted operations or `execute_self` for governance's own settings (role grants, delay updates, upgrades, ownership transfer). Emergency `pause` and `unpause` stay immediate.
- The controller calls the central pool over the typed `LiquidityPoolInterface`, reads prices from Reflector, RedStone, and the first-party XOXNO oracle adapter, calls the aggregator router for strategy swaps, and moves tokens.
- The central pool does hub-asset-scoped accounting and token custody for requests the controller authorizes. It calls no oracle, router, governance, or other pool.

The controller is the single user-facing risk authority. The pool is the single custody surface.

## Role actors

The controller defines no roles of its own. Every admin action on it is owner-gated (`#[only_owner]`, and the owner is governance); every other maintenance entrypoint listed below is open to any authorized caller — there is no `KEEPER`, `REVENUE`, or on-chain `ORACLE` role on the controller.

| Actor | Where | What it does |
| --- | --- | --- |
| Users / liquidators / integrators | Controller entrypoints | Supply, borrow, repay, withdraw, liquidate, flash loans, strategies |
| Governance owner | Governance, not a role | Deploys the controller; immediate pause/unpause; accepts ownership transfer |
| `PROPOSER` | Governance role | Schedules any `AdminOperation` through `propose`; each operation's inputs are validated before it queues |
| `EXECUTOR` | Governance role | Runs a `Ready` operation through `execute` or `execute_self` when an explicit executor is passed |
| `CANCELLER` | Governance role | Cancels a pending operation |
| `ORACLE` | Governance role | Granted to the owner by default; used only by test-only immediate oracle forwarders excluded from the release build. Production oracle changes go through `PROPOSER` like any other admin change |
| Keeper (off-chain) | Not a role — calls open controller entrypoints | `update_indexes`, `update_account_threshold`, `clean_bad_debt`, plus the off-chain `ExtendFootprintTtl` keepalive |
| Revenue caller (off-chain) | Not a role — calls open controller entrypoints | `claim_revenue`, `add_rewards`; funds route to the configured accumulator, not to the caller |

The on-chain `renew_account` TTL keepalive is caller-auth gated to the account owner. The off-chain `ExtendFootprintTtl` keepalive the keeper service runs needs no on-chain role — any wallet with XLM for fees can keep storage alive.

There used to be an `ORACLE`-gated `disable_token_oracle` admin op that could brick a market's pricing outright. It was removed. Winding a risky listing down now goes through the per-spoke `paused` (blocks supply/borrow/withdraw/repay) and `frozen` (blocks new supply/borrow only) flags on `SpokeAssetConfig` instead, which contain exposure without making the asset unpriceable. See [ADR 0011](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0011-pause-and-freeze-matrix.md).

## The ownership boundary

The controller owns the central pool. Every pool endpoint that mutates accounting, runs maintenance, or upgrades the pool WASM is gated by `#[only_owner]`, where the owner is the controller. A user cannot reach pool state directly; liquidity accounting passes through controller risk and oracle checks first.

[ADR 0001](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0001-controller-pool-ownership-boundary.md) records the one-central-pool decision and its accepted cost: the pool holds all listed token balances, so a pool-code bug has wider impact than a separate-pool deployment. Governance timelock plus immediate pause reduce admin risk; the controller still carries the user-facing risk logic that needs audit coverage.

## Design model at a glance

- Numeric domains: token-native at the token boundary, WAD for USD values and health factor, RAY for rates and indexes. See [[Accounting and Numeric Domains]].
- Scaled balances: positions are stored in RAY against per-market indexes, and interest accrues by advancing one shared index per market. See [ADR 0002](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0002-per-side-scaled-balance-storage.md).
- Oracle reads: price resolution is fail-closed everywhere, with no permissive mode. The distinction is which flows read a price at all — `borrow`, a debt-bearing `withdraw`, `liquidate`, and `clean_bad_debt` do; `supply`, `repay`, and a debt-free `withdraw` skip the oracle entirely. See [[Oracle System]].
- Pause and freeze: a global pause blocks risk-increasing flows only, never exits or liquidations. Per-spoke `paused`/`frozen` flags contain a single-market incident. See [ADR 0011](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0011-pause-and-freeze-matrix.md) and [[Security]].
- Flash loans: the pool settles by balance snapshot and post-repayment check. See [[Flash Loans and Strategies]].
- Liquidation bonus: scales with how far underwater a position is, tuned per spoke via a three-parameter curve. See [ADR 0012](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0012-per-spoke-liquidation-curve.md) and [[Risk and Liquidations]].
- Bad debt: unrecoverable residual debt is socialized through the pool's supply index, floored to a minimum. See [[Risk and Liquidations]].

## See also

- [[Controller]]
- [[Central Pool]]
- [[Governance and Timelock]]
- [[Protocol Invariants]]
