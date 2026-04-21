# Pay With Points

## What This Scenario Covers

Use this page when a transaction spends loyalty value instead of only earning it.

## When To Use It

Use this scenario when:

- the customer wants to redeem points during checkout
- a purchase combines normal basket handling with a points-backed payment effect
- the channel needs to know whether the account has enough available balance

## Actors and Inputs

- identified loyalty account
- current basket or transaction context
- spend intent from operator or customer
- current balance and reservation-sensitive account state

## Recommended Flow

```mermaid
flowchart TD
    A[Account identified] --> B[Read balance and account state]
    B --> C{Enough available value?}
    C -->|No| D[Stop and explain]
    C -->|Yes| E[Preview transaction if needed]
    E --> F[Create pay-with-points transaction]
    F --> G[Re-read state if UI needs confirmation]
```

## Key Decisions

### Why check balance before submission?

Pay-with-points requests can fail for business reasons even when the payload is structurally valid. A balance and account-state check reduces avoidable failures.

### Why is available balance not always equal to total balance?

Reserved or locked value may not be spendable at that moment. Treat reservation-sensitive state as part of spend eligibility.

## Failure Modes and Edge Cases

- Account status can block spend flows even when the identifier resolves successfully.
- Reserved value can make the apparent balance look larger than the currently spendable amount.
- Preview is useful when the operator needs confidence before committing the redemption path.

## Related Capability Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Transaction Service](/guides/usage/capabilities/transaction-service)

## Related API References

- [Account API reference](/account)
- [Transaction API reference](/transaction)
