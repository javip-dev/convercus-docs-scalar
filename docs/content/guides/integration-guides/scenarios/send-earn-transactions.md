# Send Earn Transactions

## What This Scenario Covers

Use this page when you need to submit a completed purchase so Convercus can rate it as an earn transaction.

This scenario focuses on:

- choosing the correct transaction path
- deciding when to preview
- preserving stable identifiers for duplicate handling and reconciliation
- understanding which receipt-level business rules matter before submission

## When To Use It

Use this scenario when:

- a completed purchase should award loyalty value
- a POS or webshop sends a receipt to Convercus
- the purchase may be account-linked or anonymous
- the channel needs to validate the expected effect before committing the write

## Actors and Inputs

- a completed receipt
- program and interaction context
- account or identifier when the purchase is loyalty-connected
- stable external transaction reference when available
- line items, totals, product identifiers, and partner/store context

## Recommended Flow

```mermaid
flowchart TD
    A[Completed receipt] --> B{Loyalty account known?}
    B -->|No| C[Use standalone transaction flow]
    B -->|Yes| D[Use account-linked transaction flow]
    C --> E{Need dry run?}
    D --> E
    E -->|Yes| F[Preview first]
    E -->|No| G[Create transaction]
    F --> H[Validate totals, identifiers, and expected rating]
    H --> G
    G --> I[Allow for short read-after-write lag]
```

Recommended order:

1. Only send completed receipts.
2. If the receipt is tied to a loyalty account, use the account-linked transaction surface.
3. If the receipt is not tied to an account, use the standalone transaction surface.
4. Preview first when the expected effect is uncertain or the operator needs confirmation.
5. Persist only after totals, identifiers, and transaction context are internally consistent.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Preview an anonymous or non-account transaction | `POST /transactions/preview` | `externalId`, transaction type, receipt totals, line items, product identifiers, partner/store/interaction context. |
| 2 | Create an anonymous or non-account transaction | `POST /transactions` | Use after preview or when the channel is ready to commit. Keep `externalId` stable and unique. |
| 3 | Preview an account-linked transaction | `POST /accounts/{accountId}/transactions/preview` | `accountId`, `externalId`, `EARNTRANSACTION`, receipt totals, line items, product identifiers, partner/store/interaction context. |
| 4 | Create an account-linked transaction | `POST /accounts/{accountId}/transactions` | Commits the earn flow for the account. Allow short read-after-write lag. |
| 5 | Read by external reference after submission | `GET /transactions?externalId=...` | Use the same external reference supplied by the source system. |

## Key Decisions

### Should every purchase be sent?

Send completed receipts, including receipts without loyalty connection, when the program expects Convercus to hold the transaction history or support later incentivization. Do not send partial-payment artifacts or commission artifacts as separate incentivizable receipts.

### When should preview be used?

Use preview when the client needs to validate likely outcome without publishing the write. This is the safest option for pre-checkout validation or operator review flows.

### What should be stable across systems?

Treat `externalId` and product identifiers as consistency anchors. They help avoid duplicate receipt handling and keep product-based incentive logic reliable.

## Failure Modes and Edge Cases

- Writes are event-driven, so immediate read-after-write visibility can lag briefly.
- A duplicated external reference can be rejected or handled as a duplicate protection path.
- Receipt totals and line-item totals must agree before submission.
- Discounts should not be modeled as separate merchandise line items.
- Missing partner or store enrichment may degrade the read model without failing the base write.

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
