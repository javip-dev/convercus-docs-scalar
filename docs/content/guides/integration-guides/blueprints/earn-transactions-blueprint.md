# Earn Transactions Blueprint

Use this blueprint when a retail channel needs the orchestration for sending loyalty-relevant purchases into Convercus.

## Flow Overview

```mermaid
flowchart TD
    A[Completed purchase] --> B{Loyalty identity known?}
    B -->|Yes| C[Use account-linked transaction flow]
    B -->|No| D[Use transaction flow without account context]
    C --> E{Need dry run?}
    D --> E
    E -->|Yes| F[Preview]
    E -->|No| G[Create transaction]
    F --> G
    G --> H[Allow for short read-after-write lag]
```

## Decision Points

- Only submit completed receipts.
- Use preview when the operator or checkout flow needs confidence before commit.
- Keep external transaction references stable and unique.
- Keep product identifiers consistent across channels so incentive logic stays predictable.

## Business Rules and Failure Modes

- Receipt totals and line-item totals must reconcile.
- Product exclusions and bonus logic should not be implemented as client-side filtering of the receipt.
- Duplicate external references create duplicate-handling and double-incentivization risk.
- Event-driven persistence means a successful write may not be visible immediately everywhere.

## Related Guides

- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions)
- [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules)
- [Transaction FAQ](/guides/usage/faqs/transaction-faq)
