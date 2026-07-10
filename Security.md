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
| `contracts/controller`, `contracts/pool`, `contracts/governance`, `contracts/aggregator`, `contracts/xoxno-oracle-adapter`, `contracts/defindex-strategy`, `contracts/flash-loan-receiver`, plus shared `common/` and `interfaces/` | Third-party dependencies (Soroban SDK, OpenZeppelin Stellar contracts, Reflector oracle); report those upstream |
| The Makefile and `configs/script.sh` operator path that deploys and configures the protocol | Issues that require already-compromised operator keys (the governance owner or a governance role holder) |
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

The protocol is pre-audit. External audit artifacts will be published with the corresponding release once available. Until then, the mainnet launch policy gates public unpause on audit closure (see [Mainnet launch hardening](#mainnet-launch-hardening) below).

## Threat model

The repository carries a [STRIDE](https://github.com/XOXNO/rs-lending-xlm/blob/main/STRIDE.md) analysis of governance, controller, and pool, plus their boundary to the aggregator and oracle adapter. Each threat is tagged Low/Medium/High/Informational and paired with a disposition: fixed, mitigated, or accepted with a documented reason. Two entries were accepted as residual risk on 2026-07-09 after an external-audit cross-reference: **Tamper.7** (the interest-rate model has no explicit minimum-notional floor; bounded by the 6-decimal asset floor, no reproducible under-accrual found) and **DoS.9** (the aggregator's token whitelist has no size cap; owner-gated with no attacker-controlled growth path). Neither required a code change. The one open Medium item, **DoS.2** (a single bad price feed can block liquidation of a multi-asset account), has an interim mitigation — oracle-free `repay` lets a user de-risk to zero debt without touching the oracle — and stays open pending a more complete fix.

## Fail-closed oracle stance

Solvency-relevant pricing has one fail-closed rule: a price resolves through up to two independent providers (Reflector SEP-40, RedStone, or the first-party Xoxno adapter) cross-checked against a per-market tolerance band, or the call reverts. There's no permissive variant that accepts a degraded or single-source price on a solvency-relevant path.

Oracle exposure differs by flow, not by relaxing that rule, but by whether the flow reads a price at all:

- `supply` and `repay` never call the oracle, so they keep working through an oracle outage.
- `withdraw` skips the oracle when the account carries no debt.
- `borrow`, a debt-bearing `withdraw`, `liquidate`, `clean_bad_debt`, and any strategy leg that leaves the account with debt resolve every priced position through the fail-closed path — a missing, stale, or out-of-band source reverts the call rather than proceeding on one provider.
- Price-resolving views use the same fail-closed path and aren't proof a later mutation will succeed.

An unconditional clock-skew gate rejects future-dated feeds on every read, and per-market sanity bounds reject absurd prices even when a single source corroborates them. Liquidation's deviation gate rejects out-of-band divergence rather than seizing collateral at a price only one source corroborates.

The full rationale and per-flow table live in [[Architecture Decisions]] (ADR 0003 and ADR 0004) and in the [[Oracle System]] page.

## Mainnet launch hardening

Moving to mainnet changes the risk profile, so launch is gated rather than automatic. The protocol starts paused, controller upgrades auto-pause, governance owns the controller, protocol-affecting admin changes wait the timelock, and pause and unpause stay immediate emergency actions. Per [ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md), public unpause is gated on:

- external audit findings closed, accepted with rationale, or formally deferred;
- the verification acceptance matrix run against the target commit, with results recorded in launch evidence;
- a 14-day testnet soak with no unresolved P0/P1 incidents, accounting drift, stale TTL windows, or oracle configuration drift;
- governance deployed, owning the controller, with the mainnet delay set to `TIMELOCK_MIN_DELAY_LEDGERS = 34,560` (about 48 hours);
- governance `PROPOSER`, `EXECUTOR`, and `CANCELLER` duties assigned to separate operational addresses before public unpause, with delegated `EXECUTOR` and `CANCELLER` kept distinct (the contract enforces this for delegated grants) — the controller itself has no `KEEPER`/`REVENUE`/`ORACLE` roles; its maintenance calls (`update_indexes`, `renew_account`, and similar) are permissionless by design, and the keeper is an off-chain service, not an on-chain role;
- keeper configuration enumerating every launched market (`HubAssetKey`);
- live monitoring and alerting for caps, reserves, oracle freshness and deviation, health-factor distribution, liquidatable accounts, bad-debt events, index and TTL freshness, revenue, timelock operations, and privileged calls;
- a completed pause drill on testnet.

Initial mainnet exposure is capped: USD 250,000 total protocol TVL, USD 100,000 total protocol borrow, USD 100,000 per-market supply, USD 50,000 per-market borrow, off-chain policy enforced on-chain through per-asset `supply_cap`/`borrow_cap`. Caps rise only after 7 consecutive incident-free days, staged the same way for each increase. Authority follows responsibility boundaries: the governance owner must be a multisig or multi-party custody setup, the deployer key must not retain launch authority, and no single hot key holds all roles.

The on-chain timelock behind these controls, its typed operation, non-decreasing delay, operation expiry, and immediate emergency surface, is specified in ADR 0010 and described in [[Governance and Timelock]].

## See also

- [[Formal Verification]]
- [[Testing and Quality]]
- [[Architecture Decisions]]
- [[Oracle System]]
