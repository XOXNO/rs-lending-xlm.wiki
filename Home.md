# XOXNO Lending

XOXNO Lending is a collateralized lending protocol on Stellar Soroban. Suppliers provide assets to lending markets and earn interest. Borrowers use accepted collateral to borrow within the account's limits.

An account groups collateral and debt under one set of risk rules. Interest and price changes affect its health. If the account becomes unhealthy, liquidation can repay debt by seizing collateral; unrecoverable debt can reduce supplier balances.

## Learn the protocol

Follow these pages in order to understand the main concepts and actions:

1. [[Architecture Overview]] — markets, shared liquidity, spokes, and accounts.
2. [[Health Factor and Collateral]] — borrowing capacity and the liquidation boundary.
3. [[Interest Rates]] — how supplied balances and debt accrue interest.
4. [[Managing Positions]] — supply, borrow, repay, withdraw, and account authority.
5. [[Risk and Liquidations]] — liquidation, repayment incentives, and supplier losses.

[[Oracle System]] explains the prices used in risk decisions. [[Governance and Timelock]] explains administrative powers and restrictions. [[Security]] covers trust assumptions, evidence limits, and private vulnerability reporting.

## Use integrated operations

[[Flash Loans and Strategies]] compares operations that complete within one transaction:

- [[Flash Loans]] — borrow liquidity and repay principal plus fee before the transaction ends.
- [[Strategies]] — leverage, collateral and debt swaps, Blend migration, and callback borrowing.
- [[Vault Integration]] — supply-only DeFindex vault accounts.

## Integrate, review, or contribute

| Goal | Start with |
| --- | --- |
| Call the protocol or interpret results | [[Controller]] |
| Understand custody and market accounting | [[Central Pool]] |
| Check units, shares, and rounding | [[Accounting and Numeric Domains]] |
| Review safety properties and design constraints | [[Protocol Invariants]] and [[Architecture Decisions]] |
| Build and contribute | [[Building and Contributing]] |
| Select tests or formal checks | [[Testing and Quality]] and [[Formal Verification]] |

The wiki describes the [source repository](https://github.com/XOXNO/rs-lending-xlm). Deployed contract versions, owners, prices, and configuration must be checked on the selected network; documentation does not establish deployment or audit status.
