# Formal Verification

This page describes how XOXNO Lending proves protocol invariants with Certora, how the specs map to the contracts, and how to run the prover.

The protocol uses [Certora Sunbeam](https://docs.certora.com/en/latest/docs/sunbeam/index.html) to verify critical invariants. Specs are Rust functions annotated with CVLR `#[rule]`, compiled to WASM, and discharged by Certora's SMT prover.

> **Status: pre-audit.** Formal verification is one track in the launch acceptance matrix, not a finished proof set. Profiles must complete *without failed rules*, and several heavy configs are documented as timeout-prone (you run them one rule at a time). This page does not claim every property is proven.

Sources: [`certora/README.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/certora/README.md), [`certora/profiles.json`](https://github.com/XOXNO/rs-lending-xlm/blob/main/certora/profiles.json), and the invariant inventory in [`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md).

## How specs map to contracts

The specs are partitioned by crate and WASM boundary (`common`, `pool`, `controller`), not by proof theme. Each layer documents its domain invariants in its own `spec/README.txt`.

```text
certora/
├── common/          # fixed-point and rate math
├── pool/            # pool accounting and summary-contract proofs
├── controller/      # solvency, liquidation, oracle, strategy rules
│   ├── harness/
│   ├── confs/
│   └── spec/        # README.txt — domain invariant + conf map
├── shared/          # cross-contract summaries
├── scripts/         # run_profile.py, run-all.sh, check_orphans.py, check_invariant_coverage.py
├── profiles.json    # sanity | fast | core | critical | heavy | manual | all
└── compile_all.sh
```

Each layer carries one proof domain:

| Layer | WASM | Proof domain |
| --- | --- | --- |
| `common` | `common.wasm` | Fixed-point math (`math`) and the interest-rate model (`rates`). |
| `pool` | `pool.wasm` | Pool accounting integrity, additivity, and summary-contract proofs. |
| `controller` | `controller.wasm` | Solvency, liquidation, oracle composition and tolerance, strategy, health, market guards, spoke accounting, flash loan, controller-pool consistency. |

Health rules (`certora/controller/spec/health_rules.rs`) use a ghost variable to track whether a solvency gate ran, and skolemize the reserve being checked so a rule can existentially quantify over "some position the account holds" instead of enumerating every asset. `health.conf` is in the reliable cloud tier below, so this pattern is cheap enough to run routinely.

### Production boundary

Production crates expose only `#[cfg(feature = "certora")]` hooks. Rule bodies, harnesses, and summary implementations live under `certora/`. Summary call sites use `apply_summary!` in production, because CVLR wraps the summarized function at its definition site.

Controller proofs that summarize pool calls count as accounting evidence only after `pool/confs/summary-contract.conf` passes. This is the Aave-style lemma-before-main ordering the README prescribes: prove the pool summary, then rely on it in controller solvency.

## WASM artifacts

Production-deploy and Certora WASM share one tree under `artifacts/wasm/`. Conf files point their `files` field at the prebuilt `certora/*.wasm`, so the hosted prover skips `stellar contract build`. You rebuild locally, then submit.

| Path | Built by | Used for |
| --- | --- | --- |
| `deploy/pool.wasm`, `deploy/controller.wasm` | `make deploy-artifacts` | Mainnet deploy and upgrades |
| `certora/common.wasm`, `certora/pool.wasm`, `certora/controller.wasm` | `make certora-wasm` | All Certora conf `files` entries |

```bash
make wasm-artifacts          # both deploy + certora
make certora-wasm            # prover only (rebuild after contract/spec changes)
```

`make certora-wasm` builds with `stellar contract build --optimize=false`. The Stellar WASM optimizer can emit bytecode that passes `wasm-validate` but trips a Certora internal error on large controller builds:

```text
Inconsistent ref stack sizes in preds ... FunctionIndex_294
```

A stale or optimized artifact reproduces that error and cascades into spurious `Violated` sanity rules. Re-run `make certora-wasm` and submit the fresh artifact. Mainnet deploy still uses the optimized WASM from `make deploy-artifacts`.

## Running the prover

### Local checks

These run `cargo check` and the alignment scripts. They do not invoke the SMT prover.

```bash
./certora/compile_all.sh
./certora/compile_all.sh --wasm   # also builds + checks certora WASM
```

`compile_all.sh` checks every `certora` feature path, then runs `check_orphans.py` (conf ↔ `#[rule]` alignment) and `check_invariant_coverage.py` (`INVARIANTS.md` ↔ spec modules). Treat these as the spec-hygiene gate.

### Hosted prover profiles

```bash
./certora/scripts/run_profile.py --list
./certora/scripts/run-all.sh sanity
./certora/scripts/run_profile.py fast
./certora/scripts/run_profile.py core
./certora/scripts/run_profile.py critical
./certora/scripts/run_profile.py heavy
```

| Profile | Purpose |
| --- | --- |
| `sanity` | Reachability and non-vacuity smoke. 14 reachability rules. CI runs this on manual dispatch. |
| `fast` | Stable subset: math, rates, pool integrity, light controller safety. |
| `core` | Audit set: summaries, solvency, liquidation, strategy, boundary, consistency. |
| `critical` | Highest-signal accounting and safety proofs. |
| `heavy` | Expensive targeted configs (parallel-friendly). |
| `manual` | `core` plus `heavy`. |
| `all` | `fast` plus `core` plus `heavy`. |

Extra prover flags pass through after `--`:

```bash
./certora/scripts/run_profile.py fast -- --rule hf_safe_after_borrow
```

### CI

[`.github/workflows/certora-verification.yml`](https://github.com/XOXNO/rs-lending-xlm/blob/main/.github/workflows/certora-verification.yml) runs the `sanity` profile (14 reachability rules, one per matrix job) on `workflow_dispatch`. PR confidence comes from the separate `ci.yml` and `fuzz.yml` workflows; this one runs on demand and requires the `CERTORAKEY` repository secret.

## Cloud readiness tiers

Config syntax for all confs is valid (orphan and coverage checks pass). Runtime behavior in Certora cloud splits into three tiers. Heavier confs bundle many rules under `global_timeout: 7200`, which multiplies SMT work, so a job sitting at 100% for hours is timeout pressure rather than a hung portal.

| Tier | Confs | Expectation |
| --- | --- | --- |
| **A — reliable** | `common/math`, `flash_loan`, `health`, `indexes`, `positions`, `oracle`, `tolerance-math`, `liquidation-light` | Usually complete within 30–60 min. |
| **B — may timeout** | `common/rates`, `math`, `interest`, `spoke`, `liquidation`, `strategy`, `market-guard`, `controller-pool-consistency-light`, `pool/integrity`, `summary-contract`, `additivity` | Run individually; 1–2 h jobs. |
| **C — heavy / often stuck** | `solvency-*` and `boundary-*` split bundles, the confs in the `heavy` profile, `no-collateral-no-debt` | Use `--rule <one>` per invocation; expect multi-hour runs. |

For Tier B and C, submit one rule per job:

```bash
certoraSorobanProver solvency-borrow.conf --rule ltv_borrow_bound_enforced
certoraSorobanProver boundary-math.conf   --rule mul_at_max_i128
```

Run the `sanity` rules (14 reachability checks) before `fast` or `core`.

## Config policy

- `rule_sanity: "basic"` by default. Heavy configs may use `"none"` when paired with a basic-sanity config for the same rule family.
- `independent_satisfy: true` on all configs.
- `loop_iter`: `1` for light math, `2` for boundary, `3` for state rules.
- `precise_bitwise_ops: true` only for math and boundary configs.
- EVM-only options (`multi_assert_check`, `solc`, Gambit) are unused.
- `-maxCommandCount` must exceed the rule's expanded command count, or the job errors (`expanded to too many commands: N > limit`). Controller state confs set `2000000`; raise it (never lower) when a sanity rule trips the cap.

### Timeout strategy

Rules that run full position, strategy, or solvency paths can hit the `global_timeout` hard stop rather than the SMT `smt_timeout`. The provisioning levers across confs:

- `-maxCommandCount` ≥ `2000000` on every state and oracle conf. The prover default of `1000000` sits below what a single position-mutation sanity rule expands to. Pure fixed-point math confs (`common/math`, `controller/math`, `tolerance-math`) stay lower.
- `-splitParallel true` on every conf with `global_timeout: 7200`.
- Eager splitting (`-smt_initialSplitDepth 5 -depth 15`) on confs observed to hard-stop or run long: `health`, `market-guard`, `strategy`, `solvency-roundtrip`, `spoke`, `interest`, `liquidation`, `liquidation-light`, `health-gated`.

The escape hatch matches the lever the Certora and Blend pool confs use on their hardest status rules:

```json
"prover_args": [
    "-maxBlockCount 500000",
    "-maxCommandCount 2000000",
    "-splitParallel true",
    "-smt_initialSplitDepth 5",
    "-depth 15"
]
```

If a conf still hard-stops, run it one rule at a time and summarize the nonlinear hotspot (the kinked interest-rate model) instead of only raising the timeout.

## Launch acceptance criteria

[`SCF_BUILD_ARCHITECTURE.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/SCF_BUILD_ARCHITECTURE.md) §14 (Verification Surface) lists the baseline local evidence and the Certora coverage expected before mainnet launch. ADR 0009 gates public unpause on this matrix running against the target commit with results recorded, alongside the rest of the launch checklist: audit findings closed or accepted, 14 consecutive testnet days without unresolved P0/P1 incidents, governance ownership of the controller and pool, the mainnet timelock delay set, proposer/executor/canceller roles assigned, monitoring live, and a testnet pause drill.

Baseline local evidence (§14):

| Command | Scope |
| --- | --- |
| `cargo fmt --check` | Workspace formatting |
| `cargo test --workspace` | Workspace unit tests |
| `make test` | Soroban integration harness |
| `make test-pool` | Pool unit tests |
| `cargo check -p common --features certora` | Certora common harness |
| `cargo check -p pool --features certora --no-default-features` | Certora pool harness |
| `cargo check -p controller --features certora --no-default-features` | Certora controller harness |
| `cargo test --manifest-path services/keeper/Cargo.toml` | Keeper workspace tests |
| `cargo check --manifest-path tests/fuzz/Cargo.toml --bin pool_native` | Fuzz harness build gate |

Certora coverage expected before launch: math, pool accounting, controller risk, oracle rules, liquidation, flash loan, and strategy/controller-pool-consistency profiles, plus fuzz builds and replay logs, coverage reports for controller and pool critical paths, and static-analysis reports (Scout and other release-gating checks). A check counts as passed only if it ran against the current tree and its output was reviewed.

## Learning resources

- [Sunbeam docs](https://docs.certora.com/en/latest/docs/sunbeam/index.html) and [tutorials](https://certora-sunbeam-tutorials.readthedocs-hosted.com/en/latest/)
- [Certora user guide](https://docs.certora.com/en/latest/docs/user-guide/index.html)
- [Aave V3 certora](https://github.com/Certora/aave-v3-origin/tree/main/certora) for the solvency README pattern and the lemma-to-main split

## See also

- [[Testing and Quality]]: the unit, integration, fuzz, and property layers, and the workspace verification bar.
- [[Protocol Invariants]]: the invariant inventory each spec module maps back to.
- [[Security]]: the safety properties and threat model these proofs support.
- [[Architecture Decisions]]: the design rationale behind the verified behavior.

