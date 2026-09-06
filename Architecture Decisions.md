# Architecture Decisions

The protocol separates account risk, custody, pricing, and administration. These boundaries reduce duplicated logic while leaving explicit shared risks and integration constraints.

This page explains the consequences of the design. The [decision records](https://github.com/XOXNO/rs-lending-xlm/blob/main/docs/explanation/decisions/README.md) provide the detailed rationale and record status.

## Shared custody and account risk

One pool holds tokens while each hub-asset market keeps separate books. The controller applies account authority and risk rules across those markets. This supports batched settlement but makes the controller, pool, and their authorized upgrades critical to all markets.

Accounts bind permanently to a spoke. Spokes can share liquidity while applying different listing rules; they do not isolate supplier losses within the same market. [[Architecture Overview]] defines those boundaries.

## Shares, receipts, and losses

Indexed shares apply interest without rewriting every account. Directed rounding protects the relevant transfer and solvency boundaries, with explicit full-close and dust behavior. Caps limit asset exposure; a zero cap permits no new exposure.

Supported inbound operations credit actual receipts. Cash accounting does not treat unsolicited token donations as supply. These protections assume truthful token balances and supported transfer behavior.

Bad-debt cleanup allocates debt losses through the affected market's supply index. Its nonzero floor keeps conversions defined but can leave claims underbacked. Remaining supply becomes revenue; cleanup does not net matching supply and debt first. See [[Accounting and Numeric Domains]], [[Central Pool]], and [[Risk and Liquidations]].

## Prices and availability

Valuation requires all prices needed by the operation. A configured dual-source price needs both valid legs; a surviving source does not replace a failed leg. Structural source checks and sanity bounds constrain accepted prices without proving independent operators or upstream data.

Rejecting invalid prices protects valuation but can prevent debt-bearing withdrawals or liquidation. Oracle-free actions retain their own pause, listing, and liquidity gates. [[Oracle System]] owns the pricing rules and availability limits.

## Administration and emergency controls

Typed proposals bind validated administrative intent to delayed execution. Restricted immediate powers pause lending, restrict listings, and narrow price bands. Reopening uses delayed administration. Actual delay values and key custody determine the warning and recovery windows.

Global pause and listing flags have distinct effects. `frozen`, `paused`, and `no_seize` are independent; preventing entry, preventing ordinary exit, and preventing collateral seizure require different controls. [[Governance and Timelock]] and [[Risk and Liquidations]] explain their consequences.

## External transactions

Cash flash loans settle through a pool repayment pull and exact balance checks. Account strategies instead leave positions subject to final risk checks. The zero-origination-fee flash-position callback creates persistent debt, so its economic effect differs from a repaid cash flash loan.

Swap settlement measures token deltas and grants one exact input-transfer invocation. Route payloads define execution and output limits; final account solvency does not guarantee a good trade. Liquidation credit moves shares into an authorized same-spoke receiver and avoids collateral cash payout, while retaining other liquidation gates.

See [[Flash Loans]], [[Strategies]], and [[Risk and Liquidations]] for these transaction boundaries.

## Evidence boundaries

Tests, release-export checks, and formal rules cover different properties and assumptions. A test helper's exclusion from one artifact establishes only that artifact's boundary. A rule's existence or successful compilation does not establish a completed proof.

[[Protocol Invariants]] identifies properties and limits. [[Testing and Quality]] and [[Formal Verification]] explain how to assess evidence for a specific source revision and build.
