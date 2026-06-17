# Security

This page covers the security posture of `rs-lending-xlm` and how to report a vulnerability.

The authoritative source for reporting is the repository [Security policy](https://github.com/XOXNO/rs-lending-xlm/blob/main/SECURITY.md). The design rationale behind the protocol's safety properties lives in [[Architecture Decisions]].

## Reporting a vulnerability

The protocol handles vulnerabilities through private disclosure. Do not open a public issue, pull request, or discussion for a security problem. Public disclosure gives an attacker a window to exploit the issue before users can update.

- Send a private report to **security@xoxno.com**.
- Encrypt sensitive details when possible. A PGP key is available by request at the same address within one business day.

Include in the report:

- A clear description of the vulnerability and its impact.
- Step-by-step reproduction, or a proof-of-concept, citing specific commit, file, and line numbers.
- The protocol behavior you observed and what you expected.
- Your environment: Stellar network, controller and pool addresses if relevant, and toolchain versions.
- Whether the issue is already public knowledge.

### Response timeline

The protocol follows a coordinated-disclosure model. The policy commits to these targets:

| Stage | Target |
|---|---|
| Acknowledgement of receipt | within 2 business days |
| Initial triage (severity, scope) | within 5 business days |
| Status update cadence during fix | every 7 days until resolved |
| Coordinated disclosure window | 90 days from report, negotiable |

Reporters who follow the policy are credited, with consent, in the release notes that ship the fix.

### Scope

| In scope | Out of scope |
|---|---|
| `controller/`, `pool/`, `pool-interface/`, `common/` (deployed on-chain crates) | Third-party dependencies (Soroban SDK, OpenZeppelin Stellar contracts, Reflector oracle); report those upstream |
| The Makefile and `configs/script.sh` operator path that deploys and configures the protocol | Issues requiring already-compromised operator keys (Owner, KEEPER, REVENUE, ORACLE) |
| | Theoretical attacks without a reproducible proof of concept |

### Supported versions

Only the latest tagged release on the `main` branch receives security patches. Mainnet deployments track the latest release; testnet deployments can run a release candidate.

## Safe harbor

XOXNO welcomes good-faith security research that follows the policy and will not pursue legal action against researchers who:

- Report through `security@xoxno.com` rather than public channels.
- Avoid privacy violations, service disruption, and data destruction during testing.
- Use testnet or local environments for active exploitation testing.
- Do not exploit a vulnerability beyond what is necessary to demonstrate it.

## Audit status

The protocol is pre-audit. The security policy states that external audit artifacts will be published with the corresponding release once available. Until then, the mainnet launch policy gates public access on audit closure (see [Mainnet launch hardening](#mainnet-launch-hardening) below).

## Fail-closed oracle stance

Solvency-relevant pricing fails closed by design. Prices resolve through up to two independent providers (Reflector SEP-40 and RedStone) and cross-check against per-market tolerance bands, with policy chosen per flow rather than per asset:

- **Risk-increasing flows** (borrow, withdraw-with-debt, the leveraged and swap strategies, threshold migration) and **liquidation** fail closed. A missing, stale, or out-of-band source reverts rather than degrading to a single provider, so single-source prices never drive a borrow or a liquidation, even if one provider is removed or manipulated.
- **Risk-decreasing flows** (supply more collateral, repay debt, debt-free withdraw) keep working under degraded pricing so a user can still save a position, and disabled markets stay repayable. A missing primary feed still fails closed on these paths.
- An unconditional clock-skew gate rejects future-dated feeds in every mode, and per-market sanity bounds reject absurd prices even when a single source corroborates them.

Liquidation's deviation gate rejects out-of-band divergence rather than seizing collateral at a price only one source corroborates. The full rationale, the per-flow policy table, and the diversity rules live in [[Architecture Decisions]] (ADR 0003 and ADR 0004) and in the [[Oracle System]] page.

## Mainnet launch hardening

Moving to mainnet changes the risk profile, so launch is gated rather than automatic. The protocol starts paused, controller upgrades auto-pause, governance owns the controller, protocol-affecting admin changes wait the timelock, and pause and unpause stay immediate emergency actions. Per ADR 0009, public unpause is gated on:

- external audit findings closed, accepted with rationale, or formally deferred;
- the verification acceptance matrix run against the target commit, with results recorded in launch evidence;
- a 14-day testnet soak with no unresolved P0/P1 incidents, accounting drift, stale TTL windows, or oracle configuration drift;
- governance deployed, owning the controller, with the mainnet delay set to `TIMELOCK_MIN_DELAY_LEDGERS = 34,560` (about 48 hours);
- governance (`PROPOSER`, `EXECUTOR`, `CANCELLER`) and controller (`KEEPER`, `REVENUE`, emergency `ORACLE`) roles assigned to separate operational addresses, with delegated `EXECUTOR` and `CANCELLER` kept distinct (the contract enforces this for delegated grants);
- live monitoring and alerting for caps, reserves, oracle freshness and deviation, health-factor distribution, liquidatable accounts, bad-debt events, index and TTL freshness, revenue, timelock operations, and privileged calls;
- a completed pause drill on testnet.

Initial exposure stays capped through off-chain USD policy caps backed on-chain by per-asset `supply_cap` and `borrow_cap` enforcement, and it grows only after staged 7-day incident-free observation windows. Authority follows responsibility boundaries: the governance owner must be a multisig or multi-party custody setup, the deployer key must not retain launch authority, and no single hot key holds all roles.

The on-chain timelock behind these controls, its typed proposers, monotonic delay, operation expiry, and immediate emergency surface, is specified in ADR 0010 and described in [[Governance and Timelock]].

## See also

- [[Formal Verification]]
- [[Testing and Quality]]
- [[Architecture Decisions]]
- [[Oracle System]]
