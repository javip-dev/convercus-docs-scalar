# Send Earn Transactions

## What This Scenario Covers

Use this page when you need to submit a purchase so Convercus can rate it as an earn transaction.

This scenario focuses on:

- choosing the correct write path
- deciding when to preview
- understanding which receipt-level business rules matter before submission

## When To Use It

Use this scenario when:

- a completed purchase should award loyalty value
- a POS or webshop sends a receipt to Convercus
- you need to validate the effect before committing the write

## Actors and Inputs

- a completed receipt
- program and interaction context
- account or identifier when the purchase is loyalty-connected
- stable external transaction reference when available

## Recommended Flow

```mermaid
flowchart TD
    A[Completed receipt] --> B{Loyalty account known?}
    B -->|No| C[Use transaction flow without account context]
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
2. If you need a persisted loyalty-linked earn flow, use the account-linked transaction surface.
3. If the downstream effect is uncertain, preview first.
4. Persist only after totals, identifiers, and transaction context are internally consistent.

## Key Decisions

### Should every purchase be sent?

Send completed receipts, including receipts without loyalty connection, when the program expects Convercus to hold the transaction history or support later incentivization. Do not send partial-payment artifacts or commission artifacts as separate incentivizable receipts.

### When should preview be used?

Use preview when the client needs to validate likely outcome without publishing the write. This is the safest option for pre-checkout validation or operator review flows.

### What should be stable across systems?

Treat the external reference and product identifiers as consistency anchors. They are how you avoid duplicate receipt handling and how product-based incentive logic stays reliable.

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
