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

Governance embeds the OpenZeppelin `stellar-governance` timelock storage and state machine. The generic OZ scheduler stays private; ADR 0010 rejected exposing it because it could queue unvalidated calls. Governance schedules through one typed entrypoint backed by a closed `AdminOperation` enum, which keeps input validation and ABI construction inside governance.

### State machine

Operations move through the OZ lifecycle, observable through read-only views:

| State | Meaning |
| --- | --- |
| `Unset` | Unknown, never scheduled, or cancelled |
| `Waiting` | Scheduled, delay not yet elapsed |
| `Ready` | Delay elapsed, executable until expiry |
| `Done` | Executed |

Views live in [`contracts/governance/src/timelock.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/timelock.rs): `get_min_delay`, `get_operation_state`, `get_operation_ledger`, and `hash_operation`.

### Delay tiers, expiry, and units

The delay unit is ledgers. Every `AdminOperation` resolves to a delay tier:

| Constant | Value | Meaning |
| --- | --- | --- |
| `TIMELOCK_MIN_DELAY_LEDGERS` | `34_560` | Mainnet minimum delay for Standard-tier operations, about 48 hours at ~5 seconds per ledger |
| `TIMELOCK_SENSITIVE_MIN_DELAY_LEDGERS` | `120_960` | Floor for Sensitive-tier operations (~7 days), applied even when the min delay is lower |
| `TIMELOCK_MAX_DELAY_LEDGERS` | `241_920` | Upper bound a delay update can set (~14 days) |
| `TIMELOCK_OPERATION_GRACE_LEDGERS` | `120_960` | Ledgers after the ready ledger before a `Ready` operation expires |

`Sensitive` gates governance, controller, and pool WASM upgrades, plus governance and controller ownership-transfer initiation. Every other operation is `Standard`. A Sensitive operation schedules at `max(get_min_delay(), TIMELOCK_SENSITIVE_MIN_DELAY_LEDGERS)`, so code upgrades and ownership changes always wait at least a week even if the configured minimum delay is shorter.

The constructor takes the delay as a parameter, so non-mainnet deployments may run shorter delays (`contracts/governance/src/constants.rs`). A ready operation that no one executes within its grace window expires, so an abandoned proposal cannot run long after its context changed (`require_operation_not_expired`).

`update_delay` is non-decreasing and capped at `TIMELOCK_MAX_DELAY_LEDGERS`. `validate_delay_update` rejects a zero delay, any new delay below the current delay, and any delay above the 14-day cap. Shortening the delay is itself a governance-risk action, so the code permits only equal, longer, or capped-longer delays.

## Roles

The governance constructor grants the full operational role set to the admin. Definitions live in [`contracts/governance/src/access.rs`](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/access.rs).

| Role | Capability |
| --- | --- |
| `PROPOSER` | Schedules typed controller-admin and governance-self operations via `propose`. |
| `EXECUTOR` | Executes a `Ready` operation when `execute`/`execute_self` receives an explicit executor. Passing `None` leaves execution open after the delay. |
| `CANCELLER` | Cancels a pending operation. Cannot cancel a `RevokeGovRole` operation that targets their own account — a rogue canceller can't veto their own removal, but every other canceller can still veto it. |
| `ORACLE` | A known governance role, retained for the testing-only immediate executor. Production oracle config changes go through `propose`. |

A delegated `EXECUTOR` and a delegated `CANCELLER` must be different accounts. `require_executor_canceller_separation` rejects granting one role to an account that already holds the other. The owner is exempt so it can hold the full role set for recovery; [ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md) requires that owner key to be a multisig or multi-party custody setup in production.

The governance owner sits apart from these roles. The owner deploys the controller, pauses and unpauses the controller, accepts ownership transfer, and acts as the admin behind role synchronization.

## One entrypoint, one closed operation enum

Every admin action, controller-targeted or governance-self, is a variant of the `AdminOperation` enum (`contracts/governance/src/op.rs`), scheduled through a single entrypoint:

```text
Governance::propose(proposer, op: AdminOperation, salt) -> operation_id
```

This replaced an earlier design with one typed `propose_*` function per admin action. ADR 0010 dropped that approach: it grew the governance ABI linearly with every new admin action and duplicated validate/build/schedule boilerplate per function. `resolve_op` now centralizes that logic in one match arm per variant, each still carrying its own typed argument struct.

`propose` does four things:

1. Renews governance instance TTL and requires the caller hold `PROPOSER` and authorize.
2. Resolves `op` via `op::resolve_op`, which validates that variant's typed inputs inline (risk bounds, cap bounds, non-zero WASM hash, live oracle probes, and so on) and returns its `(target, function, args, delay tier)`.
3. Computes the schedule delay for that tier (see Delay tiers above).
4. Schedules the operation and returns its id. If the operation is `RevokeGovRole`, it also records the target account so `cancel` can reject a self-veto.

`AdminOperation` covers hub and spoke lifecycle, spoke-asset listing and caps, spoke liquidation curve ([ADR 0012](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0012-per-spoke-liquidation-curve.md)), position limits, minimum borrow collateral, token and Blend-pool approval, central-pool template and deployment, market creation, pool params and upgrade, controller upgrade/migration/ownership, position manager, aggregator, accumulator, oracle configuration, and oracle tolerance — plus the governance-self variants below.

## Two execution paths

Soroban prohibits generic self-reentry: a contract cannot use `invoke_contract` to call itself as if it were an external target. That restriction splits execution into two entrypoints once an operation is `Ready`.

`execute(executor, target, function, args, predecessor, salt)` runs controller-targeted operations, making a cross-contract call to the controller. It rejects `target == current_contract_address()`, since governance cannot re-enter itself.

`execute_self(executor, op, salt)` runs governance-self operations. A self-targeted cross-contract call is impossible, so this resolves the same operation via `op::resolve_op`, asserts the target is the governance contract itself, then applies the mutation inline in the same frame through `op::apply_self_op`. It shares `propose`'s operation hash, delay, ready ledger, executor authorization, and expiry check. ADR 0010 rejected generic self-targeted operations for the same self-reentry reason.

Governance-self operations: governance WASM upgrade, delay update, role grant/revoke, and ownership transfer initiation.

## Owner-immediate surface

Some actions skip the timelock. The immediate, owner-gated surface stays small:

| Action | Why immediate |
| --- | --- |
| `deploy_controller(wasm_hash)` | One-time bootstrap before a controller exists to govern. |
| `pause()` / `unpause()` | Emergency brakes forwarded to the controller. A delayed halt during an exploit or oracle incident is no brake at all, so ADR 0010 rejected timelocking pause. |
| `accept_ownership()` | The pending owner accepts an already-scheduled governance ownership transfer. |
| Read-only views | `controller`, `has_role`, `get_min_delay`, `get_operation_state`, `get_operation_ledger`, `hash_operation`, plus `resolve_market_oracle_config`/`resolve_oracle_tolerance` for previewing what a proposal would schedule. |

A test-only immediate executor (`execute_immediate`) sits behind `#[cfg(any(test, feature = "testing"))]` so the harness can configure markets in one frame. The release wasm excludes it, and it takes no part in the production admin path.

## Validate at schedule, re-check at execute

Pure input validation runs at schedule time, so a bad proposal fails before it queues. Proposing position limits with a zero side, for example, reverts inside `resolve_op`'s `SetPositionLimits` arm before scheduling.

Time-sensitive invariants can't settle at schedule time. `ConfigureMarketOracle` probes live feeds during `resolve_op`, and the controller's own `set_market_oracle_config` setter re-checks quote-market invariants when the operation executes. Feed availability can change during the delay, and the controller read path stays fail-closed for risk-increasing use after activation. See [[Oracle System]] for the resolution policy.

## Operational notes

An admin change needs at least two transactions: one schedule and one later execute. That is the cost the timelock buys.

The governance owner keeps recovery power and immediate pause/unpause; [ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md) requires that key to be a multisig or multi-party custody setup in production. The keeper service bumps governance instance and timelock storage TTL so a scheduled operation survives its delay window. The timelock `MinDelay` sits in instance-tier storage, covered by the governance instance bump.

> The protocol is pre-audit. Treat these guarantees as the design intent recorded in ADR 0010 and the contract source, not as audited properties.

## See also

- [[Oracle System]]
- [[Controller]]
- [[Security]]
- [[Architecture Decisions]]
