# Governance and Timelock

How the protocol's admin authority is held by a governance contract that owns the controller, validates admin inputs, and schedules protocol changes through an on-chain timelock.

The protocol does not let an externally-owned account act on the controller directly. A dedicated `governance` contract owns the controller, validates every admin input, and delays protocol-affecting changes through a ledger-based timelock enforced in contract state. Emergency pause stays immediate.

Source of record: [ADR 0010](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0010-governance-timelock-for-controller-admin.md). Implementation: [`contracts/governance/src/`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src), typed ABI in [`interfaces/governance/src/lib.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/governance/src/lib.rs).

## Why a contract-enforced timelock

Protocol-admin actions can change market risk parameters, oracle wiring, contract code, the central-pool template, controller roles, and governance itself. A multisig gives users no on-chain warning before such a change lands. The protocol enforces the delay in contract state so the warning window does not depend on operator process. ADR 0010 rejected an off-chain notice-only posture for that reason.

## Ownership chain

Production authority flows through one admin choke point:

```text
governance owner -> governance contract -> controller contract -> central pool
```

Governance owns the controller. The controller owns the central pool. The controller exposes thin, owner-gated setters (`#[only_owner]`); in production the owner is the governance contract. Governance runs proposal-time input validation and timelock scheduling. The controller keeps the state-dependent checks, storage writes, and events. See [[Controller]] for the setter surface and [[Central Pool]] for what the controller drives.

## Timelock model

Governance embeds the OpenZeppelin `stellar-governance` timelock storage and state machine. The generic OZ scheduler stays private; ADR 0010 rejected exposing it because it could queue unvalidated calls. Governance exposes only typed `propose_*` entrypoints, which keep input validation and ABI construction inside governance.

### State machine

Operations move through the OZ lifecycle, observable through read-only views:

| State | Meaning |
| --- | --- |
| `Unset` | Unknown, never scheduled, or cancelled |
| `Waiting` | Scheduled, delay not yet elapsed |
| `Ready` | Delay elapsed, executable until expiry |
| `Done` | Executed |

Views live in [`contracts/governance/src/timelock.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/timelock.rs): `get_min_delay`, `get_operation_state`, `get_operation_ledger`, and `hash_operation`.

### Delay, expiry, and units

The delay unit is ledgers.

| Constant | Value | Meaning |
| --- | --- | --- |
| `TIMELOCK_MIN_DELAY_LEDGERS` | `34_560` | Mainnet minimum delay, about 48 hours at ~5 seconds per ledger |
| `TIMELOCK_OPERATION_GRACE_LEDGERS` | `120_960` | Ledgers after the ready ledger before a `Ready` operation expires |

The constructor takes the delay as a parameter, so non-mainnet deployments may run shorter delays (`contracts/governance/src/constants.rs`). A ready operation that no one executes within its grace window expires, so an abandoned proposal cannot run long after its context changed (`require_operation_not_expired`).

`update_delay` is monotonic in production. `validate_delay_update` rejects a zero delay and rejects any new delay below the current delay. Shortening the delay is itself a governance-risk action, so the code permits only equal or longer delays.

## Roles

The governance constructor grants the full operational role set to the admin. Definitions live in [`contracts/governance/src/access.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/access.rs).

| Role | Capability |
| --- | --- |
| `PROPOSER` | Schedules typed controller-admin and governance-self operations. Each proposer validates inputs before queuing. |
| `EXECUTOR` | Executes a `Ready` operation when `execute` receives an explicit executor. Passing `None` leaves execution open after the delay. |
| `CANCELLER` | Cancels a pending operation. |
| `ORACLE` | A known governance role, retained for the testing-only immediate oracle forwarders. Production oracle config changes use typed proposers. |

A delegated `EXECUTOR` and a delegated `CANCELLER` must be different accounts. `require_executor_canceller_separation` rejects granting one role to an account that already holds the other. The owner is exempt so it can hold the full role set for recovery; ADR 0010 expects that owner key to be a multi-party custody setup in production.

The governance owner sits apart from these roles. The owner deploys the controller, pauses and unpauses the controller, accepts ownership transfer, and acts as the admin behind role synchronization.

## Two execution paths

Soroban prohibits generic self-reentry: a contract cannot use `invoke_contract` to call itself as if it were an external target. That restriction splits execution into two paths after the timelock marks an operation `Ready`.

Controller-targeted operations live in [`contracts/governance/src/forward.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/forward.rs). They run through the generic `execute(executor, target, function, args, predecessor, salt)`, which makes a cross-contract call to the controller. `execute` rejects `target == current_contract_address()`, since governance cannot re-enter itself.

Governance-self operations live in [`contracts/governance/src/self_timelock.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/self_timelock.rs). A self-targeted cross-contract call is impossible, so these reuse the same operation hash, minimum delay, ready ledger, executor authorization, expiry check, and OZ `set_execute_operation` transition, then apply the mutation inline in the same frame through typed `execute_*` entrypoints. ADR 0010 rejected generic self-targeted operations for the same self-reentry reason. Governance-self changes still pass through the delay.

### Each controller-targeted proposer

A `propose_*` function in `forward.rs` does six things:

1. Renews governance instance TTL.
2. Requires proposer auth.
3. Checks the caller holds `PROPOSER`.
4. Validates the operation input.
5. Builds an `Operation` targeting the controller.
6. Schedules it with `get_min_delay()`.

Controller-targeted proposers cover market oracle config and oracle tolerance, e-mode categories and members, position limits, minimum borrow collateral, token approval and revocation, the central-pool template and deployment, market (liquidity pool) creation, pool params and pool upgrade, controller role grants and revokes, controller upgrade, migration, and ownership transfer, the aggregator, and the accumulator.

### Governance-self scheduled surface

Each item pairs a `propose_*` with an inline `execute_*`:

| Propose | Execute |
| --- | --- |
| `propose_governance_upgrade` | `execute_governance_upgrade` |
| `propose_update_delay` | `execute_update_delay` |
| `propose_grant_governance_role` | `execute_grant_governance_role` |
| `propose_revoke_governance_role` | `execute_revoke_governance_role` |
| `propose_transfer_gov_own` | `execute_transfer_gov_own` |

## Owner-immediate surface

Some actions skip the timelock. The immediate, owner-gated surface stays small:

| Action | Why immediate |
| --- | --- |
| `deploy_controller(wasm_hash)` | One-time bootstrap before a controller exists to govern. |
| `pause()` / `unpause()` | Emergency brakes forwarded to the controller. A delayed halt during an exploit or oracle incident is no brake at all, so ADR 0010 rejected timelocking pause. |
| `accept_ownership()` | The pending owner accepts an already-scheduled governance ownership transfer. |
| Read-only views | `controller`, `has_role`, `get_min_delay`, `get_operation_state`, `get_operation_ledger`, `hash_operation`. |

Testing-only immediate forwarders sit behind `#[cfg(any(test, feature = "testing"))]` so the harness can configure markets in one frame. The release wasm excludes them, and they take no part in the production admin path.

## Validate at schedule, re-check at execute

Pure input validation runs at schedule time, so a bad proposal fails before it queues. Proposing position limits with a zero side, for example, reverts at `propose_set_position_limits`.

Time-sensitive invariants cannot settle at schedule time. The oracle config proposal probes the feeds before scheduling, and the controller re-checks quote-market invariants after the delay, at execution. Feed availability can change between the proposal and its execution, and the controller read path stays fail-closed for risk-increasing use after activation. See [[Oracle System]] for the resolution policy.

## Operational notes

An admin change needs at least two transactions: one schedule and one later execute. That is the cost the timelock buys.

The governance owner keeps recovery power and immediate pause and unpause; ADR 0010 requires that key to be multi-party custody in production. The keeper service bumps governance instance and timelock storage TTL so a scheduled operation survives its delay window. The timelock `MinDelay` sits in instance-tier storage, covered by the governance instance bump.

> The protocol is pre-audit. Treat these guarantees as the design intent recorded in ADR 0010 and the contract source, not as audited properties.

## See also

- [[Oracle System]]
- [[Controller]]
- [[Security]]
- [[Architecture Decisions]]

