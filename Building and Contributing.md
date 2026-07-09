# Building and Contributing

How to build the XOXNO Lending contracts, run the verification bar, and open a pull request.

XOXNO Lending is a multi-asset lending protocol for Stellar Soroban, built as a Rust Cargo workspace. The protocol is pre-audit, so every contribution must preserve protocol invariants and ship with verification evidence. Read [CONTRIBUTING.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/XOXNO/rs-lending-xlm/blob/main/CODE_OF_CONDUCT.md) before you start.

Report vulnerabilities to `security@xoxno.com`, never through public issues or pull requests. See [SECURITY.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/SECURITY.md).

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Rust | `1.95` | Pinned in [`rust-toolchain.toml`](https://github.com/XOXNO/rs-lending-xlm/blob/main/rust-toolchain.toml). `rustup` reads it inside the repo and installs the `rustfmt`, `clippy`, `rust-src`, and `rust-analyzer` components. |
| WASM target | `wasm32v1-none` | The target the deployable contracts compile to. Declared in `rust-toolchain.toml` and installed with the pinned toolchain. |
| Stellar CLI | `27.0.0` | Soroban contract support, used by `make build`, `make optimize`, and the deployment targets. Run `make install-stellar-cli` to install the exact version CI uses. |

Optional tools cover specific verification layers:

| Tool | Used for |
| --- | --- |
| `cargo-llvm-cov` | Coverage reports (`make coverage-merged`). |
| `cargo-fuzz` plus nightly Rust | Fuzz targets (`make fuzz`). |
| Certora Soroban tooling | Formal-verification profiles. |

## Build the contracts

Clone the repository and run the first build:

```bash
git clone https://github.com/XOXNO/rs-lending-xlm.git
cd rs-lending-xlm

cargo test --workspace
make build
```

`make build` compiles the controller and pool WASM artifacts. `make optimize` produces the optimized deployment binaries instead. Run `make help` to list the full local command surface.

## Run the verification bar

Run the checks that match your change before you request review.

Run the baseline on every change:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
make test          # Soroban integration harness (serialized)
make test-pool     # pool unit tests
```

`make fmt` and `make clippy` wrap the formatting and lint steps if you prefer the Makefile shortcuts.

Changes to accounting, authorization, oracle, liquidation, flash-loan, or risk logic also need verification output:

```bash
./certora/compile_all.sh
./certora/scripts/run_profile.py fast
make fuzz FUZZ_TIME=30
make proptest PROPTEST_CASES=256
```

`make wasm-size-check` builds the deploy artifacts and enforces the per-contract size budget. CI runs this exact step, so run it locally before you push contract changes.

To run the GitHub workflows in Docker with [nektos/act](https://github.com/nektos/act):

```bash
.github/scripts/act-local.sh ci          # tests.yml build-and-test job (aliased as "ci")
.github/scripts/act-local.sh ci --full   # + security-scan (slow)
make act-ci-dryrun                        # Makefile shortcut, dry run
make act-ci                               # Makefile shortcut
```

## Workspace layout

The repository is a single Cargo workspace ([`Cargo.toml`](https://github.com/XOXNO/rs-lending-xlm/blob/main/Cargo.toml)). The off-chain keeper under `services/` and the `tests/fuzz` crate are separate workspaces, excluded from the root.

```text
rs-lending-xlm/
├── common/                  # Shared math, types, events, constants, and errors
├── contracts/
│   ├── controller/          # Accounts, risk, oracle, liquidation, strategy logic
│   ├── governance/          # Timelocked protocol administration
│   ├── pool/                # Central pool accounting, indexes, revenue, flash loans
│   ├── aggregator/          # DEX aggregation router
│   ├── xoxno-oracle-adapter/# Multi-signer SEP-40 price-feed adapter
│   ├── defindex-strategy/   # Reference DeFindex vault strategy (example)
│   └── flash-loan-receiver/ # Reference flash-loan receiver (tests/examples)
├── interfaces/
│   ├── controller/          # Controller external ABI trait and client
│   ├── governance/          # Governance external ABI trait and client
│   └── pool/                # Cross-contract pool ABI used by the controller
├── services/                # Off-chain keeper service (separate workspace)
├── certora/                 # Certora formal verification specs and harness
├── tests/
│   ├── test-harness/        # Integration and property tests
│   └── fuzz/                # cargo-fuzz targets and corpora (separate workspace)
├── architecture/            # Invariants, ADRs, and architecture reference material
└── configs/                 # Market, network, and deployment configuration inputs
```

Three on-chain contracts carry the core protocol responsibilities. Governance owns the controller and timelocks protocol-admin changes. The controller is the single user-facing contract: accounts, oracle validation, risk, liquidations, flash loans, and strategies. One central pool holds liquidity and asset-scoped accounting for every listed market. The aggregator and oracle-adapter contracts are supporting infrastructure: the aggregator routes strategy swaps across DEXs, and the oracle adapter aggregates multi-signer SEP-40 price feeds. The `interfaces/` crates carry the typed Soroban ABI traits used for cross-contract calls. See [[Architecture Overview]] for the full topology.

Before you change accounting, authorization, oracle, liquidation, flash-loan, or risk logic, read [`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md), summarized in [[Protocol Invariants]].

## Contribution flow

1. **Discuss large changes first.** For a substantial protocol change, open an issue so maintainers can confirm scope, design constraints, and verification expectations before you write code.
2. **Branch from `main`.** `main` is protected and accepts changes only through pull requests.
3. **Keep changes focused.** Avoid unrelated formatting, refactors, generated artifacts, or dependency movement in the same pull request. Update the relevant invariants, tests, fuzz targets, Certora specs, or architecture notes when behavior changes. Never commit secrets, private keys, `.env` files, or local deployment state.
4. **Run the verification bar** that matches your change and capture the output.
5. **Open the pull request.** Explain what changed and why, which invariants or architecture decisions the change affects, which checks and verification profiles you ran, and any deployment, migration, governance, oracle, or operational follow-up.

### CI checks

Pull requests targeting `main` must pass the GitHub Actions CI workflow before merge:

| Check | What it runs |
| --- | --- |
| **Build & Test** | Installs the pinned toolchain and `stellar-cli`, builds the deploy artifacts under the WASM size budget (`make wasm-size-check`), runs `cargo test --workspace`, and runs clippy with warnings denied on the workspace and the fuzz crate. |
| **Security Scan (OpenZeppelin)** | Runs the OpenZeppelin Soroban security detectors over the deployable crates. On pull requests, any `CRITICAL` or `HIGH` finding fails the check. |

A third advisory job, **Scout Audit (advisory)**, runs the Scout detector toolchain and uploads its reports as an artifact. It does not block merge.

## Issues and conduct

Use public issues for bugs, documentation gaps, feature requests, and non-sensitive design discussion. Include reproducible steps, expected behavior, actual behavior, environment details, and relevant logs.

The [Code of Conduct](https://github.com/XOXNO/rs-lending-xlm/blob/main/CODE_OF_CONDUCT.md) governs all participation. Report conduct concerns and security issues to `security@xoxno.com`, never through public issues or pull requests.

## See also

- [[Architecture Overview]]
- [[Testing and Quality]]
- [[Formal Verification]]
- [[Security]]
