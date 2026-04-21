# Burn Transactions Blueprint

Use this blueprint when checkout flows spend loyalty value through points, coupons, or a combined redemption path.

## Flow Overview

```mermaid
flowchart TD
    A[Account identified] --> B[Read balance and coupon context]
    B --> C{Points, coupon, or both?}
    C -->|Points| D[Run pay-with-points flow]
    C -->|Coupon| E[Run coupon preview and redemption flow]
    C -->|Both| F[Sequence the combined redemption carefully]
    D --> G[Commit transaction]
    E --> G
    F --> G
```

## Decision Points

- Validate balance-sensitive state before attempting pay-with-points.
- Validate coupon eligibility against current basket context before redemption.
- Treat combined redemption flows as orchestration problems, not as one generic discount step.

## Business Rules and Failure Modes

- Available balance may be lower than total balance because of reservations or locked value.
- A visible coupon is not automatically redeemable for the current basket.
- Combined coupon and points flows should preserve a deterministic order in the client.

## Related Guides

- [Pay With Points](/guides/usage/scenarios/pay-with-points)
- [Redeem Coupons](/guides/usage/scenarios/redeem-coupons)
- [Account Service](/guides/usage/capabilities/account-service)
- [Coupon Service](/guides/usage/capabilities/coupon-service)
