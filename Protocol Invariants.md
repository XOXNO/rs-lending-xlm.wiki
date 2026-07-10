# Protocol Invariants

A reference restatement of the protocol's runtime safety properties, grouped by fixed-point domains, pool accounting, solvency, oracle constraints, and storage boundaries.

The authoritative source is [`architecture/INVARIANTS.md`](https://github.com/XOXNO/rs-lending-xlm/blob/main/architecture/INVARIANTS.md). When this page and the source disagree, the source wins.

An invariant is a condition preserved by every successful operation. A break points to an implementation bug, an invalid configuration, or a missing validation step. Runtime behavior comes from the Rust contracts in `common/src/`, `contracts/pool/src/`, and `contracts/controller/src/`. Section numbers below match the source file.

## Fixed-point scales

Every value lives in one scale. Convert into the target scale before comparing, storing, or transferring. Most scale bugs come from comparing asset-native amounts with WAD values, mixing WAD prices with RAY indexes, or truncating before conversion.

| Domain | Scale | Used for |
|---|---:|---|
| Asset-native | token decimals | token transfers, user-entered amounts |
| BPS | `10^4` | LTV, liquidation thresholds, fees, reserve factor, tolerances |
| WAD | `10^18` | USD values, health factor, normalized prices |
| RAY | `10^27` | rates, indexes, scaled balances |

### Rounding (§1.2)

Fixed-point multiply and divide use half-up rounding unless the call site chooses floor or truncation:

```text
mul(a, b, precision) = (a * b + precision / 2) / precision
div(a, b, precision) = (a * precision + b / 2) / b
```

Each operation differs from the exact value by at most half a unit in the target precision. Reordering a division changes the rounded result, so review call sites that move operations.

## Numeric model invariants

| Section | Invariant | Statement |
|---|---|---|
| 1.3 | Scaled balances | Positions store scaled shares; actual balances reconstruct from current indexes: `supply_actual = scaled_supply * supply_index / RAY`, `borrow_actual = scaled_debt * borrow_index / RAY`. Higher indexes produce higher reconstructed balances for a fixed scaled amount. |
| 1.4 | Borrow index never decreases | With non-negative elapsed time, utilization, and borrow rate: `interest_factor >= RAY` and `new_borrow_index >= old_borrow_index`. The rate model caps at `MAX_BORROW_RATE_RAY`; long idle intervals split into bounded chunks before compounding. |
| 1.5 | Supply index never decreases except bad debt | `new_supply_index >= old_supply_index` during normal accrual. The only path that reduces it is `apply_bad_debt_to_supply_index`, which floors at `SUPPLY_INDEX_FLOOR_RAW = 10^18` raw RAY. Revenue accrual stops at or below the floor. |
| 1.6 | Empty-market utilization | `U = borrowed_actual / supplied_actual`. If supplied value is zero, `U = 0`, so new or emptied markets have no undefined rate. |

## Pool accounting invariants

| Section | Invariant | Statement |
|---|---|---|
| 2.1 | Interest split identity | `accrued_interest = new_total_debt - old_total_debt`; `protocol_fee = accrued_interest * reserve_factor_bps / BPS`; `supplier_rewards = accrued_interest - protocol_fee`. The identity `accrued_interest = supplier_rewards + protocol_fee` holds for any new accrual branch. |
| 2.2 | Revenue bound | `0 <= revenue_ray <= supplied_ray`. Protocol revenue is a scaled supply claim; fee accrual raises `revenue_ray` and `supplied_ray` together, and revenue appreciates with the supply index until claimed. |
| 2.3 | Reserve availability | No operation transfers more liquidity than the pool holds. This covers borrow, withdraw, strategy borrow legs, flash-loan starts, and revenue claims. Reserve checks run before token transfers; mutating accounting first risks inconsistent state after a failed transfer. |
| 2.4 | Revenue claims capped by reserves | A claim cannot exceed current reserves. When reserves are lower than the realized treasury claim, the pool transfers the available amount and burns the matching scaled-revenue share, keeping `revenue_ray <= supplied_ray`. |
| 2.5 | Flash-loan repayment | Every pool flash loan exits with at least the original balance plus the fee: `pool_balance_after >= pool_balance_before + fee`. The pool's balance snapshot enforces it. See [[Flash Loans and Strategies]]. |

Interest accrual chain:

```mermaid
flowchart LR
    A[elapsed time] --> B[utilization]
    B --> C[borrow rate]
    C --> D[compound factor]
    D --> E[borrow index]
    E --> F[accrued interest]
    F --> G[supplier rewards] --> I[supply index]
    F --> H[protocol fee] --> J[revenue_ray]
```

## Account solvency invariants

### Health factor (§3.1)

Computed in USD WAD:

```text
weighted_collateral = sum(collateral_value * liquidation_threshold_bps / BPS)
total_borrow        = sum(borrow_value)
HF                  = weighted_collateral / total_borrow
```

| Condition | Meaning |
|---|---|
| `HF >= 1.0 WAD` with debt | account is solvent |
| `HF < 1.0 WAD` with debt | liquidation is available |
| no debt | `HF = i128::MAX` |

A position can carry debt so small relative to collateral that the true ratio doesn't fit `i128` — an 18-decimal asset borrowed at 1 raw unit against real collateral, for instance. That case saturates to `HF = i128::MAX` instead of reverting the borrow; every HF consumer (the post-pool risk gate, liquidation eligibility, the view) treats an astronomically over-collateralized account as healthy rather than hard-failing it.

The health factor uses liquidation thresholds, not LTV. A borrow check using liquidation thresholds would admit too much debt.

### Borrow admission (§3.2)

LTV-weighted collateral caps new debt:

```text
post_borrow_total_debt <= sum(collateral_value * loan_to_value_bps / BPS)
```

LTV gates new borrowing; the liquidation threshold gates liquidation. Configuration requires `liquidation_threshold_bps > loan_to_value_bps`.

### Liquidation progress (§3.3)

Liquidation runs only when `HF < 1.0 WAD`. Repayment is sized to restore the account to its spoke's liquidation-curve target health factor (`DEFAULT_LIQUIDATION_TARGET_HF_WAD = 1.02 WAD` unless the spoke overrides it); a requested repayment above that ideal amount is capped. The liquidation bonus interpolates linearly between the asset's base bonus and its protocol max: the scale is 0 at the target health factor, reaches 1 at or below `hf_for_max_bonus_wad`, and the increment is weighted by `liquidation_bonus_factor_bps`.

```mermaid
flowchart TD
    A{HF < 1.0 WAD?} -->|no| R[revert]
    A -->|yes| B[resolve spoke liquidation curve]
    B --> C[size repayment to target HF]
    C --> D[interpolate bonus from HF depth]
    D --> E[repay debt]
    E --> F[seize collateral + bonus, per-asset caps]
    F --> G[protocol fee on bonus]
    G --> H{bad-debt threshold met?}
    H -->|yes| I[socialize loss into supply index]
    H -->|no| J[persist account state]
    I --> J
```

Liquidation review needs before-and-after account snapshots: debt repaid, collateral seized, protocol fee on the bonus, and any bad debt pushed through the supply-index floor path. See [[Risk and Liquidations]].

## Market and oracle configuration

### Market parameter constraints (§4.1)

- `liquidation_threshold_bps > loan_to_value_bps`
- `liquidation_threshold_bps <= BPS`
- `liquidation_threshold_bps * (BPS + liquidation_bonus_bps) <= BPS * BPS` (per-asset seizure ceiling; no flat `MAX_LIQUIDATION_BONUS`)
- `liquidation_fees_bps <= BPS`
- `flashloan_fee_bps <= MAX_FLASHLOAN_FEE_BPS`
- supply cap and borrow cap are non-negative
- `reserve_factor_bps < BPS`
- `0 < mid_utilization_ray < optimal_utilization_ray < RAY`
- `optimal_utilization_ray <= max_utilization_ray <= RAY`
- rate slopes are monotonic and bounded by `MAX_BORROW_RATE_RAY`
- `MinBorrowCollateralUsd` is non-negative, and gates debt-bearing accounts through the post-pool LTV collateral check

When a spoke sets a liquidation-curve override, `validate_liquidation_curve` additionally requires:

- `WAD < target_hf_wad <= MAX_LIQUIDATION_TARGET_HF_WAD`
- `0 < hf_for_max_bonus_wad < target_hf_wad`
- `bonus_factor_bps <= BPS`

### Oracle setup constraints (§4.2)

Operators do not supply token or oracle decimals; the contracts read them on-chain during configuration. For each active market:

- token decimals come from the token contract; per-source decimals come from the configured oracle source
- Reflector decimals fall in `[1, 18]`; RedStone decimals are fixed; Xoxno decimals are probed from the adapter's SEP-40 `decimals()` at listing
- `PrimaryWithAnchor` requires an anchor source, and `primary != anchor`
- required feeds resolve during configuration
- Reflector `Twap` sources require `twap_records <= 12`
- stale-price windows stay in `[60, 86_400]` seconds
- sanity bounds: `0 < min_sanity_price_wad < max_sanity_price_wad`
- tolerance is a single band built from one `tolerance_bps` input within `[MIN_TOLERANCE, MAX_TOLERANCE]` (150..2,500 BPS)
- a `Single`-strategy market's sanity band is additionally capped at `MAX_SINGLE_SOURCE_SANITY_BAND_BPS` (1,000 BPS, i.e. 10%), measured midpoint-relative — the only defense a single unchecked source has; `PrimaryWithAnchor` markets are exempt

### Price resolution (§4.3)

`OracleStrategy` values:

- `Single` uses the primary source only, gated by the tight sanity-band cap above rather than a read-mode restriction — a spot primary is allowed if the band is tight enough.
- `PrimaryWithAnchor` uses primary and anchor, then applies the tolerance check. In production the primary must be a non-spot (TWAP) Reflector read when an anchor is present, and the pair must cross providers (any two of Reflector, RedStone, Xoxno) and never share a contract address.

With both primary and anchor available:

1. Inside the tolerance band, the resolved price is the midpoint of the two.
2. Outside the band, resolution reverts with `UnsafePriceNotAllowed`.

Both sources are required and fail closed: a missing, stale, or unreadable primary or anchor reverts the read. There is no permissive out-of-band path and no degraded primary-only mode. Permissiveness exists only as a flow choosing not to read a price at all (ADR 0004) — never as relaxed validation of a price once read.

Oracle samples dated beyond the clock-skew window always revert. Review new oracle code for timestamp handling, stale-cache behavior, and WAD normalization.

```mermaid
flowchart TD
    A["token_price(asset)"] --> B{"cache hit?"}
    B -->|yes| Z["return cached feed"]
    B -->|no| C{"market usable?"}
    C -->|no| R1["revert"]
    C -->|yes| D{"OracleStrategy"}
    D -->|Single| S["primary source"]
    D -->|PrimaryWithAnchor| T["primary + anchor"]
    S --> E["staleness, sanity, future checks"]
    T --> E
    E --> F{"strategy"}
    F -->|Single| G["primary price"]
    F -->|PrimaryWithAnchor| H{"inside tolerance band?"}
    H -->|yes| I["midpoint"]
    H -->|no| R2["revert"]
    G --> Z
    I --> Z
```

## Storage and boundaries

### Governance, controller, and pool boundary (§5.1)

Governance owns the production controller and routes protocol-admin changes through typed timelock proposers. The controller depends on the pool ABI, not pool internals. The central pool is owner-gated: accounting and maintenance mutations require controller ownership, WASM upgrades require the owner, and the pool makes no protocol-level risk decisions. See [[Governance and Timelock]] and [[Central Pool]].

### Account storage layout (§5.2)

Account state splits into three storage families so unrelated positions never load into memory:

| Family | Contents |
|---|---|
| `AccountMeta(account_id)` | account metadata |
| `SupplyPositions(account_id)` | `Map<Address, AccountPositionRaw>` collateral, carries the open-time risk snapshot |
| `BorrowPositions(account_id)` | `Map<Address, DebtPositionRaw>` debt, carries only the scaled share |

The asset address is the map key; the storage family identifies the side. Rows do not duplicate asset, account id, or side. Side-map writes remove empty maps and extend metadata TTL when metadata exists; account removal deletes metadata and both side maps.

### TTL maintenance (§5.3)

Persistent state requires explicit TTL extension. Keeper keepalive covers shared market and e-mode state, account metadata and position maps, governance/controller/pool instance state, and the central pool's asset-keyed `Params` and `State` rows. New persistent keys need a TTL path, and position updates must not force unrelated side maps into memory.

## Design commitments (§6)

Changing any of these requires protocol review:

- Half-up rounding is the default for fixed-point multiply and divide.
- Protocol revenue is stored as scaled supply.
- Token and oracle decimals are discovered on-chain during configuration.
- Account storage splits by side to avoid loading unrelated positions.
- Strategy routes are validated against controller commitments, not trusted from an off-chain quote or router response alone. See [[Flash Loans and Strategies]].

## Verification matrix (§7)

| Area | Runtime | Verification |
|---|---|---|
| Numeric model | `common::math::fp`, `common::math::fp_core`, `common::rates`, pool cache and views | `math_rules`, `fp_math`, `fp_ops`, `index_rules`, `rates_and_index`, `interest_rules` |
| Pool accounting | pool interest, reserve checks, revenue claims, flash-loan entry points | `solvency_rules`, `boundary_rules`, `flash_loan_rules`, `flow_e2e`, `flow_strategy`, `fuzz_strategy_flashloan` |
| Account solvency | controller helpers, borrow and liquidation positions, pool seizure logic | `health_rules`, `position_rules`, `liquidation_rules`, `fuzz_liquidation_differential` |
| Market and oracle config | validation modules, governance config, oracle composition, cache reads | `oracle_rules`, `oracle_compose_rules`, `tolerance_math_rules`, oracle tests, config tests |
| Storage and boundaries | governance contracts, pool ABI, account storage, TTL renewal, keeper `ExtendFootprintTtl` | build graph, governance/controller/pool tests, storage tests, `account_ttl_regression_tests` |

Evidence locations: Certora rules in `certora/{common,pool,controller}/spec/*_rules.rs`; fuzz and property tests in `tests/fuzz/fuzz_targets/` and `tests/test-harness/tests/`. See [[Formal Verification]] and [[Testing and Quality]].

## Re-verification checklist (§8)

Re-run the relevant tests, fuzz targets, and Certora rules after changing:

- fixed-point arithmetic, rate curves, or index updates
- pool reserve accounting, `cash`, or protocol revenue accounting
- liquidation, health-factor, or LTV admission logic
- oracle configuration or price resolution
- account storage layout or TTL keepalive paths
- governance, controller, or pool ABI signatures

Minimum properties to confirm: scaled-to-actual reconstruction; `revenue_ray <= supplied_ray`; the interest split identity; health factor around `1.0 WAD`; borrow admission against LTV; the supply-index floor during bad-debt socialization; reserve caps for borrow, withdraw, flash loan, and revenue claim.

## See also

- [[Accounting and Numeric Domains]]
- [[Risk and Liquidations]]
- [[Flash Loans and Strategies]]
- [[Formal Verification]]
- [README.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/README.md)
- [SECURITY.md](https://github.com/XOXNO/rs-lending-xlm/blob/main/SECURITY.md)
