# Pay With Points

## What This Scenario Covers

Use this page when a transaction spends loyalty value instead of only earning it.

This scenario focuses on checking account state before spend, previewing when useful, and submitting the account-linked transaction that represents the points-backed payment effect.

## When To Use It

Use this scenario when:

- the customer wants to redeem points during checkout
- a purchase combines normal basket handling with a points-backed payment effect
- the channel needs to know whether the account has enough available balance
- the operator or customer needs confidence before committing the spend path

## Actors and Inputs

- identified loyalty account
- current basket or transaction context
- spend intent from operator or customer
- current balance and reservation-sensitive account state
- stable external transaction reference

## Recommended Flow

```mermaid
flowchart TD
    A[Account identified] --> B[Read balance and account state]
    B --> C{Enough available value?}
    C -->|No| D[Stop and explain]
    C -->|Yes| E{Need dry run?}
    E -->|Yes| F[Preview account transaction]
    E -->|No| G[Create pay-with-points transaction]
    F --> H[Validate spend effect]
    H --> G
    G --> I[Re-read state if UI needs confirmation]
```

Recommended order:

1. Identify the account and confirm it is eligible for spend behavior.
2. Read balance before attempting the transaction.
3. Preview when the client needs to validate the effect before commit.
4. Create the account-linked pay-with-points transaction.
5. Re-read account or balance state if the UI needs confirmation after the write.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Read account state | `GET /v2/accounts/{accountId}` | `accountId`, account status. A resolved account may still be blocked for spend behavior. |
| 2 | Read point balance | `GET /accounts/{accountId}/balance` | Total points and locked points; available value may be lower than total balance. |
| 3 | Preview points spend | `POST /accounts/{accountId}/transactions/preview` | `accountId`, `PAYWITHPOINTSTRANSACTION`, spend amount or value, `externalId`, basket context. |
| 4 | Commit points spend | `POST /accounts/{accountId}/transactions` | Use after validation. Keep `externalId` stable for reconciliation and duplicate handling. |

## Key Decisions

### Why check balance before submission?

Pay-with-points requests can fail for business reasons even when the payload is structurally valid. A balance and account-state check reduces avoidable failures.

### Why is available balance not always equal to total balance?

Reserved or locked value may not be spendable at that moment. Treat reservation-sensitive state as part of spend eligibility.

### When should preview be used?

Use preview when the operator, customer, or integration layer needs confidence before committing the spend path. Preview should not be treated as a persisted transaction.

## Failure Modes and Edge Cases

- Account status can block spend flows even when the identifier resolves successfully.
- Reserved value can make the apparent balance look larger than the currently spendable amount.
- Preview is useful when the operator needs confidence before committing the redemption path.
- Writes can have short read-after-write lag before every account view reflects the result.

## Related Capability Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Transaction Service](/guides/usage/capabilities/transaction-service)

## Related API References

- [Account API reference](/account)
- [Transaction API reference](/transaction)
