# Building and Contributing

This guide covers local setup, contract builds, and preparing a focused pull request. For protocol concepts, start with [[Architecture Overview]].

## Set up the workspace

The repository pins Rust `1.95`, including the `rustfmt` and `clippy` components and the `wasm32v1-none` contract target. The Makefile and CI use Stellar CLI `28.0.0`.

Install Git and `rustup`, then clone the repository and run the initial build and tests:

```bash
git clone https://github.com/XOXNO/rs-lending-xlm.git
cd rs-lending-xlm
make install-stellar-cli
make build
make test
```

`rustup` selects the pinned toolchain inside the repository. Build the WASM before testing: the test suite uses contract artifacts as fixtures. `make test` includes the feature flags required by the workspace tests.

Additional tools depend on the check: fuzzing uses nightly Rust and `cargo-fuzz`, coverage uses `cargo-llvm-cov`, and mutation testing uses `cargo-mutants`. Certora has a separate setup described in [[Formal Verification]].

## Build artifacts

Choose an artifact target for the task. Building an artifact does not deploy a contract.

| Command | Output or purpose |
| --- | --- |
| `make build` | Builds workspace contract WASM under `target/wasm32v1-none/release/`. |
| `make build-one CRATE=controller` | Builds one contract package. |
| `make deploy-artifacts` | Prepares deployment artifacts under `artifacts/wasm/deploy/`. |
| `make wasm-size-check` | Builds deployment artifacts, checks size budgets, and checks for prohibited testing entrypoints. |
| `make help` | Lists the available workflows. |

Use the deployment artifact target for deployment preparation. Formal verification uses separate focused artifacts; those are covered in [[Formal Verification]].

## Find the relevant source

The root Cargo workspace contains shared code, interfaces, contracts, mocks, and the in-process test harness. The keeper, lending exporter, and fuzz package have their own workspaces.

| Directory | Purpose |
| --- | --- |
| `common/` | Shared arithmetic, types, events, and errors. |
| `contracts/` | Lending, governance, pricing, position NFT, swap, oracle, and vault strategy contracts. |
| `interfaces/` | Typed interfaces for cross-contract calls. |
| `mock/` | Test oracles, receivers, and supporting contracts. |
| `tests/test-harness/` | Shared fixtures and integration scenarios. |
| `tests/fuzz/` | Fuzz targets and seed inputs. |
| `tests/integration/` | Live network integration scripts. |
| `certora/` | Formal rules, fixtures, summaries, and configurations. |
| `services/` | Keeper and lending exporter. |
| `configs/` | Network, market, and deployment inputs. |
| `docs/reference/` | Architecture, formulas, and protocol invariants. |
| `docs/explanation/` | Threat model and design decisions. |

Before changing protocol behavior, read [[Protocol Invariants]] and [[Security]]. The [[Controller]] and [[Central Pool]] pages explain the main contract responsibilities.

## Prepare a contribution

Discuss substantial protocol changes in an issue before implementation. Use private reporting for suspected vulnerabilities: email [security@xoxno.com](mailto:security@xoxno.com).

Keep a pull request focused. Separate unrelated cleanup, generated files, and dependency updates from the behavior change. Never commit secrets, private keys, environment files, or local deployment state.

A protocol change should identify the affected authorization, accounting, risk, pricing, storage, or external-call boundary. Update the matching tests, documentation, and formal rules when their behavior or assumptions change. [[Testing and Quality]] explains how to select checks by scope.

The pull request description should state:

1. The problem and resulting behavior.
2. The affected users, invariants, or trust boundaries.
3. The checks that ran and their results, including skipped checks and limitations.
4. Any configuration, deployment, governance, migration, or operational follow-up.

Public issues should include reproducible steps, expected behavior, observed behavior, and environment details. The repository's code of conduct applies to issues, pull requests, and reviews.

## Sources and next steps

- [Toolchain](https://github.com/XOXNO/rs-lending-xlm/blob/main/rust-toolchain.toml), [workspace manifest](https://github.com/XOXNO/rs-lending-xlm/blob/main/Cargo.toml), and [build targets](https://github.com/XOXNO/rs-lending-xlm/blob/main/Makefile).
- [Contribution guide](https://github.com/XOXNO/rs-lending-xlm/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/XOXNO/rs-lending-xlm/blob/main/CODE_OF_CONDUCT.md).
- Continue to [[Testing and Quality]] for validation, then [[Formal Verification]] for proof workflows.
