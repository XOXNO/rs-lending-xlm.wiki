# Architecture Overview

How XOXNO Lending is split across three contracts, who calls what, and where the ownership boundaries sit.

XOXNO Lending is a multi-asset lending protocol for Stellar Soroban. It runs on three production contracts with a strict ownership chain: governance owns the controller, and the controller owns one central pool. Each contract has one job, and each boundary between them is enforced in code.

> The protocol is pre-audit. Treat the contracts as unaudited until a published report says otherwise.

## Three contracts, three jobs

A monolithic lending contract would mix protocol administration, account risk, and token custody into one upgrade surface and one state machine. XOXNO Lending splits those concerns:

| Contract | Owns | Source |
| --- | --- | --- |
| Governance | Admin input validation, timelock scheduling, immediate pause | [contracts/governance/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src) |
| Controller | Account state, oracle policy, risk checks, liquidation, flash loans, strategies | [contracts/controller/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/controller/src) |
| Central pool | Token custody, per-market accounting, indexes, reserves, revenue, rate updates | [contracts/pool/src](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/pool/src) |

Asset separation inside the pool uses storage keys (`PoolKey::Params(asset)` and `PoolKey::State(asset)`), not separate contracts. One pool call can process a batch that touches several assets while keeping each market's accounting row independent.

## System topology

```mermaid
flowchart TB
    User["User / integrator"]
    GovOwner["Governance owner"]
    Proposer["PROPOSER role"]
    Executor["EXECUTOR role"]
    Canceller["CANCELLER role"]
    Keeper["KEEPER role"]
    OracleRole["ORACLE role"]
    RevenueRole["REVENUE role"]

    subgraph Protocol["Protocol contracts"]
        Governance["Governance"]
        Controller["Controller"]
        Pool["Central pool<br/>asset-keyed markets"]
    end

    subgraph External["External contracts"]
        Token["SAC / SEP-41 token contracts"]
        Reflector["Reflector oracle contracts"]
        RedStone["RedStone price-feed contracts"]
        Router["Aggregator router"]
        Accumulator["Revenue accumulator"]
    end

    User -->|"supply, borrow, repay, withdraw, liquidate, flash_loan, strategies"| Controller
    GovOwner -->|"deploy, pause, ownership"| Governance
    Proposer -->|"schedule admin ops"| Governance
    Executor -->|"execute ready ops"| Governance
    Canceller -->|"cancel pending ops"| Governance
    Governance ==>|"timelocked owner calls"| Controller
    Keeper -->|"index sync, threshold updates, bad-debt cleanup"| Controller
    OracleRole -->|"emergency oracle disable"| Controller
    RevenueRole -->|"revenue claim, reward injection"| Controller

    Controller ==>|"owner-gated calls"| Pool

    Controller --> Reflector
    Controller --> RedStone
    Controller --> Router
    Controller --> Token
    Pool --> Token
    Controller --> Accumulator
```

## Who calls what

The call graph runs one direction:

- Users, liquidators, and integrators call the controller for `supply`, `borrow`, `repay`, `withdraw`, `liquidate`, `flash_loan`, and the leverage strategies (`multiply`, `swap_debt`, `swap_collateral`, `repay_debt_with_collateral`).
- Governance owns the controller. Protocol-affecting admin changes pass through typed `propose_*` entrypoints and run only after the timelock delay. Emergency `pause` and `unpause` stay immediate.
- The controller calls the central pool over the typed `LiquidityPoolInterface`, reads prices from Reflector and RedStone, calls the aggregator router for strategy swaps, and moves tokens.
- The central pool does asset-scoped accounting and token custody for requests the controller authorizes. It calls no oracle, router, governance, or other pool.

The controller is the single user-facing risk authority. The pool is the single custody surface.

## Role actors

| Actor | Roles live in | Responsibilities |
| --- | --- | --- |
| Users / liquidators / integrators | User boundary | Supply, borrow, repay, withdraw, liquidate, flash loans, strategies |
| Governance owner | Governance | Deploys the controller; immediate pause/unpause; accepts ownership transfer |
| `PROPOSER` | Governance | Schedules typed controller-admin and governance-self operations; validates inputs before queuing |
| `EXECUTOR` | Governance | Executes ready operations after the delay |
| `CANCELLER` | Governance | Cancels pending operations |
| `KEEPER` | Controller | `update_indexes`, `update_account_threshold`, `clean_bad_debt` |
| `ORACLE` | Controller | `disable_token_oracle` for emergency oracle shutdown |
| `REVENUE` | Controller | `claim_revenue`, `add_rewards` |

The on-chain `renew_account` TTL keepalive is caller-auth gated to the account owner, not a role. The off-chain `ExtendFootprintTtl` keepalive run by the keeper service needs no on-chain role; any wallet with XLM for fees can keep storage alive.

## The ownership boundary

The controller owns the central pool. Every pool endpoint that mutates accounting, runs maintenance, or upgrades the pool WASM is gated by `#[only_owner]`, where the owner is the controller. A user cannot reach pool state directly; liquidity accounting passes through controller risk and oracle checks first.

[ADR 0001](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0001-controller-pool-ownership-boundary.md) records the one-central-pool decision and its accepted cost: the pool holds all listed token balances, so a pool-code bug has wider impact than a separate-pool deployment. Governance timelock plus immediate pause reduce admin risk; the controller still carries the user-facing risk logic that needs audit coverage.

## Design model at a glance

- Numeric domains: token-native at the token boundary, WAD for USD values and health factor, RAY for rates and indexes. See [[Accounting and Numeric Domains]].
- Scaled balances: positions are stored in RAY against per-market indexes, and interest accrues by advancing one shared index per market. See [ADR 0002](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0002-per-side-scaled-balance-storage.md).
- Oracle policy: risk-increasing actions require validated prices; risk-decreasing actions accept looser prices. See [[Oracle System]].
- Flash loans: the pool settles by balance snapshot and post-repayment check. See [[Flash Loans and Strategies]].
- Bad debt: unrecoverable residual debt is socialized through the pool's supply index, floored to a minimum. See [[Risk and Liquidations]].

## See also

- [[Controller]]
- [[Central Pool]]
- [[Governance and Timelock]]
- [[Protocol Invariants]]
