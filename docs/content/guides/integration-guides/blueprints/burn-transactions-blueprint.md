# Burn Transactions Blueprint

Use this blueprint when checkout flows spend loyalty value through points, coupons, or a combined redemption path.

This blueprint explains the orchestration. Use the linked scenarios for endpoint-level implementation guidance.

## Flow Overview

```mermaid
flowchart TD
    A[Account identified] --> B[Read balance and coupon context]
    B --> C{Points, coupon, or both?}
    C -->|Points| D[Run pay-with-points flow]
    C -->|Coupon| E[Run coupon preview and redemption flow]
    C -->|Both| F[Choose deterministic order]
    D --> G[Commit transaction or redemption]
    E --> G
    F --> H[Apply one path first, then evaluate the other against updated basket/account context]
    H --> G
```

## Scenario Map

| Need | Use this scenario | Main surfaces |
| --- | --- | --- |
| Spend account points at checkout | [Pay With Points](/guides/usage/scenarios/pay-with-points) | Account API, Transaction API |
| Apply or redeem coupons | [Redeem Coupons](/guides/usage/scenarios/redeem-coupons) | Coupon API, Account API |
| Combine coupons and points | Use both scenarios and define the sequence explicitly | Account API, Coupon API, Transaction API |

## Orchestration Decisions

- Validate account and balance-sensitive state before attempting pay-with-points.
- Validate coupon eligibility against current basket context before redemption.
- Treat combined coupon and points flows as orchestration problems, not as one generic discount step.
- Pick a deterministic order for combined flows so basket totals, coupon eligibility, and spend value are evaluated predictably.

## Business Rules and Failure Modes

- Available balance may be lower than total balance because of reservations or locked value.
- A visible coupon is not automatically redeemable for the current basket.
- Coupon redemption and points spend can both depend on the current account and transaction context.
- Combined coupon and points flows should preserve a deterministic order in the client.

## Related Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Coupon Service](/guides/usage/capabilities/coupon-service)
- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Transactions](/guides/key-concepts/transactions)
