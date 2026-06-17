# XOXNO Lending

A multi-asset lending protocol for Stellar Soroban, built around a governance, controller, and central-pool architecture.

Governance owns the controller and timelocks protocol-admin changes. The controller owns account state, oracle validation, risk checks, liquidations, flash loans, and strategy entrypoints. One central pool contract holds liquidity and asset-scoped accounting for every listed market.

> **Status: pre-audit.** Mainnet launch is gated by the hardening policy in [ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md) and the acceptance matrix in [SCF_BUILD_ARCHITECTURE.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md). Read [[Security]] before relying on this code.

## Start here

- New to the protocol? Read [[Architecture Overview]] for the system topology and how the contracts fit together.
- Integrating or auditing? Go to [[Controller]] (the single user-facing contract), then [[Risk and Liquidations]] and [[Protocol Invariants]].
- Contributing? See [[Building and Contributing]].

## Map of the wiki

### Contracts
- [[Controller]] — the user-facing contract: accounts, market setup, risk, liquidation, flash loans, strategies.
- [[Central Pool]] — the controller-owned liquidity contract: asset-keyed custody, indexes, reserves, rate updates, flash-loan settlement.
- [[Governance and Timelock]] — controller ownership, admin-input validation, the ledger-based timelock, and emergency pause.
- [[Oracle System]] — dual-source pricing with tolerance bands and the fail-closed policy for risk-increasing actions.

### Protocol mechanics
- [[Accounting and Numeric Domains]] — scaled balances, shared indexes, and the token / WAD / RAY numeric domains.
- [[Risk and Liquidations]] — health factor, LTV and liquidation thresholds, e-mode, and the liquidation flow.
- [[Flash Loans and Strategies]] — balance-snapshot flash loans and the balance-delta-validated aggregator strategies.
- [[Protocol Invariants]] — the solvency, oracle, and accounting invariants the protocol maintains.

### Design, security, and verification
- [[Architecture Decisions]] — the ADRs behind the load-bearing design choices.
- [[Security]] — reporting, safe harbor, and the protocol's security posture.
- [[Formal Verification]] — the Certora proof setup and how to run it.
- [[Testing and Quality]] — unit, integration, and property/fuzz testing, plus the verification bar.

### Development
- [[Building and Contributing]] — toolchain, build, checks, and the pull-request flow.

## Repository

The [source repository](https://github.com/XOXNO/rs-lending-xlm) holds the contracts, deployment tooling, architecture records, and verification assets. Key references:

- [README](https://github.com/XOXNO/rs-lending-xlm/blob/main/README.md)
- [SCF_BUILD_ARCHITECTURE.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md) — system topology and launch gates
- [architecture/INVARIANTS.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md)
- [architecture/decisions/](https://github.com/XOXNO/rs-lending-xlm/tree/main/architecture/decisions)
