# Flash Loans and Strategies

Atomic flows perform their required steps in one transaction: if settlement or final validation fails, the transaction rolls back.

| Goal | Read |
| --- | --- |
| Borrow cash temporarily and repay principal plus fee in a callback | [[Flash Loans]] |
| Open leverage, change debt or collateral, repay from collateral, migrate from Blend, or open a callback-funded position | [[Strategies]] |
| Supply a DeFindex vault's assets to a lending market | [[Vault Integration]] |

Cash flash loans finish with exact token repayment and leave no lending debt. Account strategies finish with the resulting position passing its risk checks. The DeFindex adapter exposes supply positions through the vault strategy interface.

For shared foundations, see [[Managing Positions]], [[Health Factor and Collateral]], [[Interest Rates]], and [[Central Pool]].
