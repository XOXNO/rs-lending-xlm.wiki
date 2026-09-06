# Governance and Timelock

Governance controls protocol administration through scheduled operations. Most changes require a delay measured in Stellar ledgers; restricted emergency actions take effect immediately.

## Authority and ownership

The governance deployment helpers make governance the owner of the controller and price aggregator. The controller administers the central pool and position NFT. Market configuration, contract upgrades, and changes to this authority can affect user funds.

The swap aggregator and XOXNO oracle have separate administrators. Their ownership, signer management, fees, and upgrades do not automatically inherit the lending governance timelock. A contract owner address alone does not establish multisig custody or a minimum review period.

## Roles

The constructor makes its administrator the governance owner and grants that address all five operational roles. Roles can also be delegated through scheduled operations.

| Role | Authority |
| --- | --- |
| `PROPOSER` | Schedules supported administration operations. Only the governance owner can propose governance or controller ownership transfers. |
| `EXECUTOR` | Authorizes execution when an explicit executor address is supplied. Omitting that address allows anyone to execute a ready operation. |
| `CANCELLER` | Cancels pending ordinary operations, subject to the revocation and recovery exceptions below. |
| `GUARDIAN` | Immediately pauses the controller, tightens listing flags, and creates empty hubs or spokes. |
| `ORACLE` | Immediately narrows an existing price sanity band. Other oracle configuration changes require scheduling. |

A delegated account cannot hold both `EXECUTOR` and `CANCELLER`. The governance owner is exempt and retains all five roles. The contract also prevents role revocation from removing the last proposer or removing an operational role from the owner.

The owner has additional authority for one-time controller and price-aggregator deployment, immediate revocation of delegated `GUARDIAN` and `ORACLE` roles, and scheduling canceller recovery.

## Scheduling and execution

A proposer selects a supported operation and its arguments through `propose`. Governance validates the inputs covered by that operation, assigns its delay, and records an operation identifier. The scheduling interface accepts a fixed set of administration operations; it does not expose a generic scheduler for arbitrary contract calls.

After the delay, execution must match the scheduled target, function, arguments, predecessor, and salt. External operations use `execute`; governance operations use `execute_self`. A separate entrypoint executes canceller recovery. All paths enforce readiness, the execution window, and the optional executor authorization rule.

Proposal validation does not guarantee that execution succeeds. Contract state, oracle availability, or other conditions can change during the delay, and target contracts apply their execution-time checks.

### Delay tiers

Let `minimum` be the deployed governance contract's configured minimum delay. The source defines these effective delays:

| Tier | Delay in ledgers | Operations |
| --- | --- | --- |
| Standard | `minimum` | Market and risk configuration, ordinary oracle configuration, unpause, delay updates, and other supported operations outside the Sensitive tier. |
| Sensitive | `max(minimum, 12)` | Governance, controller, pool, position NFT, and price-aggregator upgrades; governance and controller ownership transfers; governance role grants and revocations; aggregator address changes; global position-manager changes; forced bad-debt socialization. |
| Recovery | `max(minimum, 518,400)` | Owner-proposed replacement of delegated cancellers. |

Both repository network configurations set `minimum` to **12 ledgers**. The `34,560`-ledger constant is a suggested constructor value, not an enforced minimum. These are source and configuration values, not measurements of a deployed contract. Use `get_min_delay` and the deployed code to establish the actual review window.

A delay-update operation can retain or increase the configured minimum, up to `241,920` ledgers. It cannot reduce it. Changing the compiled tier floors requires a governance code upgrade.

Ledger counts are the enforceable units. At an assumed five seconds per ledger, 12 ledgers is about one minute, 34,560 about two days, 241,920 about fourteen days, and 518,400 about thirty days. Actual elapsed time depends on ledger production.

### Readiness and expiry

`get_operation_ledger` returns the scheduled ready ledger. Execution is allowed through that ledger plus `120,960` ledgers, approximately seven days at five seconds per ledger. After this grace window, execution fails even if the operation state view reports `Ready`.

Successful execution removes the scheduled operation record. Cancellation also clears it, so an `Unset` view does not distinguish an unknown operation from a completed or cancelled one. Use transaction and event history alongside state views to track outcomes.

## Emergency restrictions and reopening

`GUARDIAN` can set a listing's `paused`, `frozen`, or `no_seize` flag to `true`. The immediate interface rejects changing an enabled flag back to `false`. Clearing flags requires a delayed listing edit, and reopening the controller requires a delayed `Unpause` operation.

`ORACLE` can raise a sanity band's minimum price or lower its maximum price, subject to validation. Widening the band requires delayed oracle configuration. A narrow band can make prices unusable and stop valuation-dependent actions; immediate authority is therefore still a security and availability responsibility.

Controller construction and controller upgrades pause the controller. Other component upgrades do not provide that same pause guarantee. Global pause and listing flags affect different actions; see [[Risk and Liquidations]] and [[Oracle System]] for their effects on exits and liquidation.

## Cancellation and recovery

A canceller cannot cancel a role-revocation operation targeting its own account. Another canceller can still cancel that operation. A proposer also cannot propose its own role revocation or the owner's role revocation.

The owner can schedule replacement of the delegated canceller set through the Recovery tier. This operation cannot be cancelled. Execution preserves the owner's canceller role and applies executor/canceller separation to replacement accounts. Recovery addresses canceller obstruction; it does not restore a lost owner key.

## Ownership transfers

Governance and controller ownership-transfer proposals require the current governance owner as proposer and use the Sensitive delay. A controller ownership target must be a contract address. Once a governance transfer is executed, the pending owner accepts it before its deadline.

Governance acceptance also transfers access-control administration and all five owner-held operational roles to the new owner, removing those roles from the previous owner. Other delegated role assignments remain in place.

## Reference

The [governance interface](https://github.com/XOXNO/rs-lending-xlm/blob/main/interfaces/governance/src/lib.rs), [operation definitions](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/op.rs), and [timelock constants](https://github.com/XOXNO/rs-lending-xlm/blob/main/contracts/governance/src/constants.rs) describe the contract interface and delay rules. See [[Security]] for authority assumptions and review limits.
