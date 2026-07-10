# Testing and Quality

This page describes the test layers that guard XOXNO Lending and the workspace checks every change must pass before review.

The protocol is pre-audit, so each change has to preserve invariants and carry verification evidence. The suite runs in layers: pure-math fuzzing at the bottom, contract-level unit and property tests in the middle, and live-testnet end-to-end exercises at the top. [[Formal Verification]] with Certora runs as a separate track.

Sources: [`CONTRIBUTING.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/CONTRIBUTING.md), [`tests/test-harness/README.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/tests/test-harness/README.md), [`tests/fuzz/README.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/tests/fuzz/README.md), [`tests/integration/README.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/tests/integration/README.md), [`SCF_BUILD_ARCHITECTURE.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md) §14, and [ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md).

## The layers at a glance

| Layer | Where | What it checks |
| --- | --- | --- |
| Function fuzzing | `tests/fuzz/fuzz_targets/{fp_math,rates_and_index,fp_ops}.rs` | Pure fixed-point math, rounding, overflow, rate and index transitions. Fast and cheap. |
| Native pool fuzzing | `tests/fuzz/fuzz_targets/pool_native.rs` | Pool constructor, index update, rewards, views, reserve invariants without token-transfer setup. |
| Protocol-flow fuzzing | `tests/fuzz/fuzz_targets/{flow_e2e,flow_strategy}.rs` | Byte-mutation op streams over multi-asset user flows, liquidations, flash-loan failure paths, strategy routes, rollback. |
| Property tests (proptest) | `tests/test-harness/tests/fuzz/` | Randomized contract scenarios asserting named invariants over full controller and pool WASM. |
| Unit and integration | `tests/test-harness/` (library `src/`, scenarios `tests/`) | In-process Soroban scenarios: positions, oracle, pool math, strategies, governance, meta. |
| Live e2e | `tests/integration/` | Real Stellar testnet exercise via the `stellar` CLI, friendbot, and the XOXNO aggregator. |
| Mutation testing | `contracts/`, `common/` (via `cargo-mutants`) | Checks that tests actually fail when production code is mutated. |
| Coverage | `common/`, `contracts/`, `tests/test-harness/` (via `cargo-llvm-cov`) | Line coverage across controller, pool, and harness tests. |
| Miri | `common/src/math/fp_core.rs` tests | Undefined-behavior checks for pure `i128` fixed-point helpers. |
| Formal verification | `certora/` | SMT proofs of solvency, liquidation, oracle, and accounting invariants. See [[Formal Verification]]. |

## In-process test harness

`tests/test-harness/` carries most of the coverage. It deploys controller and pool WASM inside a `soroban-sdk` test `Env`, wires mock oracles and aggregators, and exposes a fluent API for supply, borrow, liquidation, and strategy flows. Build the contract WASM first with `make build`.

```rust
use test_harness::prelude::*;

let mut t = LendingTest::new()
    .standard_two_asset()   // builder extension from fixtures
    .build();

t.supply(ALICE, "USDC", 10_000.0);
t.borrow(ALICE, "ETH", 1.0);
```

Scenarios group into one Cargo test binary per domain (`tests/<domain>/main.rs`):

| `--test` | Coverage |
| --- | --- |
| `smoke_test` | Fast end-to-end sanity: supply, borrow, liquidate, interest, e-mode, revenue. |
| `controller` | Positions, supply/borrow/repay/withdraw, liquidation, admin, e-mode, flash loan, keeper, views. |
| `governance` | Admin-input validation on the governance forwarders: market creation, asset config, IRM, position limits, oracle config and tolerance probing. |
| `oracle` | Tolerance bands, staleness, dual-source, TWAP, RedStone, Xoxno (incl. a real-adapter e2e), DEX USD repricing. |
| `pool` | Interest curves, rewards, revenue, pool math. |
| `strategy` | Multiply, swap collateral and debt, router guards, happy and edge paths. |
| `fuzz` | Proptest properties (see below). |
| `meta` | Footprint, budget breakdown, chaos and stress sims, invariants, reentrancy, TTL. |

Liquidation alone splits across seven modules by role: happy-path smoke, input-validation coverage, quantitative math invariants, boundary behavior, mixed-decimal pairs, the e-mode combo, and anti-ratchet bonus regression (partial liquidations can't extract more collateral per unit of debt repaid than a single liquidation would). That split tracks the implementation complexity the architecture reference flags.

Tests follow `test_<entry>_<condition>_<expected>` naming, such as `test_supply_rejects_zero`. Expected failures use `try_*` helpers with `assert_contract_error`.

> Soroban env state is not thread-safe. Always pass `--test-threads=1`.

```bash
cargo test -p test-harness -- --test-threads=1
cargo test -p test-harness --test controller -- --test-threads=1
cargo test -p test-harness --test smoke_test -- --test-threads=1

# Makefile shortcuts
make test
make test-one FILE=controller
make test-match PATTERN=liquidation
```

The harness disables Soroban budget metering by default. Opt in with `LendingTest::new().with_budget_enabled()` to test resource limits.

## Property tests

Property tests live in `tests/test-harness/tests/fuzz/`. Each names an invariant and runs randomized scenarios over the full controller and pool WASM. Failures shrink to minimal cases stored in committed `*.proptest-regressions` files, which replay automatically. `PROPTEST_CASES` sets the case count (Makefile default `256`).

| Property | Asserts |
| --- | --- |
| `prop_accounting_conservation` | Solvency inequality, supply/borrow/revenue conservation (±4 units), non-negative reserves, monotonic supply and borrow indexes after random op sequences. |
| `prop_owner_only_endpoints_reject_unauthed` | Privileged controller endpoints reject calls with no mocked auth. |
| `prop_governance_endpoints_reject_unauthed` | Every governance entrypoint rejects unauthed calls: the timelock `propose_*` proposers and the governance-self meta-admin. |
| `prop_strategy_under_budget` | `multiply` either succeeds with live HF, fails cleanly, or panics only with budget-related messages. |
| `prop_multiply_leverage_hf_safe` | Successful multiply: HF ≥ 1 WAD, zero router allowance, flash guard cleared; failed multiply leaves no dangling account. |
| `prop_strategy_swap_collateral_balance_delta` | Empty swap payload rejected; valid payload yields collateral and zero allowance. |
| `prop_short_aggregator_rejected` | An aggregator that transfers input but returns zero output is rejected; flash guard cleared. |
| `prop_liquidation_matches_bigrational_reference` | Production liquidation USD and per-asset seizure match an exact `BigRational` reference within documented ULP bounds. |

```bash
make proptest PROPTEST_CASES=256
make proptest-one TEST=prop_accounting_conservation PROPTEST_CASES=1000
PROPTEST_CASES=10000 cargo test --release -p test-harness --test fuzz -- --test-threads=1
```

The operation alphabet (`ops.rs`) drives weighted random sequences over two users and three assets (Supply, Borrow, Repay, Withdraw, Advance, ClaimRevenue). Each property asserts its invariants after every step, whether the op succeeded or reverted.

## Fuzzing

`tests/fuzz/` holds the `cargo-fuzz` package. It exercises inputs unit tests never enumerate: fixed-point rounding, index accrual, liquidation edges, multi-step flows, strategy routing, auth boundaries, TTL behavior, and accounting conservation.

```bash
make fuzz-build                 # compile libFuzzer targets
make fuzz FUZZ_TIME=60          # fast math/native targets
make fuzz-contract FUZZ_TIME=60 # full protocol flow targets
make miri-common                # UB checks for pure fixed-point math
```

`make fuzz` runs the cheap function targets (`fp_math`, `rates_and_index`, `fp_ops`). `make fuzz-contract` runs the protocol-flow targets (`flow_e2e`, `flow_strategy`, `pool_native`). Flow seeds are valid fixed-width operation streams, and you minimize a crash with `cargo fuzz tmin` before keeping it as evidence. Coverage replays the existing corpus through instrumented targets and filters out harness, dependency, and stdlib code, so reports focus on `common/`, `controller/`, and native `pool/` source. The corpus, artifacts, and coverage output stay local and git-ignored.

[`.github/workflows/fuzz.yml`](https://github.com/XOXNO/rs-lending-xlm/blob/main/.github/workflows/fuzz.yml) runs a short PR smoke (function fuzzing plus property tests), longer nightly and manual campaigns (function, protocol-flow, and property), and Miri on the fixed-point math subset. It uploads artifacts and regression files on failure.

## Mutation testing and coverage

`cargo-mutants` checks that a test actually fails when production code is mutated — a passing suite over unmutated code isn't proof the tests assert anything. `make mutants` runs the broad sweep over `common/` and the controller's `helpers/` module. Scoped targets keep a single run under about 10 minutes: `make mutants-math`, `make mutants-rates`, `make mutants-pool`, `make mutants-pool-interest`, `make mutants-oracle-policy`, `make mutants-controller-positions`, `make mutants-controller-strategies`, `make mutants-common`. Install with `cargo install cargo-mutants --locked`; workspace-wide excludes live in `.cargo/mutants.toml`, output lands in `mutants.out/` (git-ignored).

```bash
make mutants                    # common/ + controller/src/helpers/
make mutants-pool                # pool crate
MUTANTS_JOBS=8 make mutants-common
```

`make coverage` (alias for `make coverage-merged`) runs `common`, `pool`, `controller`, and `test-harness` tests under `cargo-llvm-cov` and writes an lcov file plus a markdown summary to `target/coverage/`. `make coverage-controller` and `make coverage-pool` scope to one contract.

## Live testnet integration harness

`tests/integration/` runs the protocol end-to-end against live Stellar testnet using the `stellar` CLI, friendbot, and the XOXNO swap aggregator. It is built as lego bricks: primitives (`lib/`), then flows (`flows/`), then scenarios (`scenarios/`).

For throughput it splits the suite into independent self-contained worlds, each with its own controller, pool, governance, wallets, and markets, that run concurrently. Wall-clock then tracks the slowest lane rather than the sum. The split follows the aggregator boundary:

| Lane | Phases | Oracle / venue |
| --- | --- | --- |
| `agg` | lifecycle + strategies + admin + governance | live Reflector + XOXNO aggregator |
| `liq` | liquidation + caps | mock oracles, venue-free |
| `stress` | stress | mock oracles, venue-free |

```bash
make integration-wasm   # build controller, pool, governance, flash receiver, mock oracles

# Release e2e: three parallel lanes, each gated (what CI runs)
RUN_TS=$(date +%Y%m%d-%H%M%S) bash tests/integration/scenarios/parallel_e2e.sh

# Single serial world (debugging / resume)
RUN_TS=$(date +%Y%m%d-%H%M%S) bash tests/integration/scenarios/full_e2e.sh
```

Each lane is gated independently, and the run is green only when all three are. The release gate (`assert_green.sh`) requires every recorded action to be `ok`, `xfail`, `read`, or a non-error simulation, with no unresolved `FAIL` in any lane. Each run writes a `runs/<RUN_TS>/` directory: a markdown report (every action with status, tx hash, and declared Soroban resources), a machine-readable `actions.tsv`, a resumable `state.env`, and per-action logs. Width-probe research scenarios (the 20-feed liquidation walks) run manually and record a `research` status for intentional frontier misses.

The flows cover real-market supply/borrow/repay/withdraw (single and bulk), flash loan plus all five failure modes, every strategy via aggregator routes, partial, full, bulk, and e-mode liquidations with bad-debt socialization, admin and pause gates, the governance timelock lifecycle on a governance-owned controller, and a 20-mock-market stress frontier driven by fee-less simulation probes.

## Workspace verification bar

Before requesting review, run the checks that match your change (see [`CONTRIBUTING.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/CONTRIBUTING.md)):

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
make test
make test-pool
```

Protocol-sensitive changes also include verification output:

```bash
./certora/compile_all.sh
./certora/scripts/run_profile.py fast
make fuzz FUZZ_TIME=30
make proptest PROPTEST_CASES=256
```

> Use `cargo test --workspace`, not `--all-features`. The `certora` feature changes linkage and breaks the normal test build.

You can mirror CI locally with [nektos/act](https://github.com/nektos/act) through `.github/scripts/act-local.sh` or `make act-ci`.

## Launch gates

[ADR 0009](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/decisions/0009-mainnet-launch-hardening-and-operational-control.md) sets the conditions for public mainnet unpause. The baseline verification evidence is the command list in [`SCF_BUILD_ARCHITECTURE.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md#14-verification-surface) §14: `cargo fmt --check`, `cargo test --workspace`, `make test`, `make test-pool`, the Certora `--features certora` harness checks, keeper tests, and the fuzz build gate. On top of that, launch requires full Certora profiles, fuzz replay logs, coverage reports, and static-analysis reports, all run against the target commit with the output reviewed.

On top of that evidence, before public unpause:

- External audit findings are closed, accepted with rationale, or deferred with a written decision.
- Testnet runs 14 consecutive days with no unresolved P0/P1 incidents, unexplained accounting drift, stale TTL windows, or oracle configuration drift.
- Governance owns the controller, and the mainnet timelock delay is at least `TIMELOCK_MIN_DELAY_LEDGERS` (34,560 ledgers, 48h).
- Governance `PROPOSER`, `EXECUTOR`, and `CANCELLER` duties are assigned; delegated `EXECUTOR` and `CANCELLER` can't be the same address.
- Monitoring covers market caps, reserves, oracle freshness and deviation, health-factor distribution, liquidatable accounts, bad-debt events, index freshness, TTL windows, timelock operations, privileged calls, and revenue claims.
- A testnet pause drill confirms pause blocks gated mutations, views stay usable, and unpause restores operation.
- Keeper configuration enumerates every launched `HubAssetKey`.

Any unresolved P0/P1 incident, unexplained accounting drift, or launch-blocking audit finding holds public unpause until it's resolved or deferred with documented risk acceptance.

## See also

- [[Formal Verification]]: the Certora proof track.
- [[Building and Contributing]]: environment setup and the pull-request checklist.
- [[Protocol Invariants]]: the invariant inventory tests and rules map back to.
- [[Risk and Liquidations]]: the liquidation behavior the liquidation test modules and the `BigRational` reference pin down.

