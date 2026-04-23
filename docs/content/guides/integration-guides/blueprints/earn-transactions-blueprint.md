# Earn Transactions Blueprint

Use this blueprint when a retail channel needs the high-level orchestration for sending loyalty-relevant purchases into Convercus.

This blueprint explains the decision tree. Use the linked scenario and payload guides for implementation details.

## Flow Overview

```mermaid
flowchart TD
    A[Completed purchase] --> B{Loyalty identity known?}
    B -->|Yes| C[Use account-linked transaction flow]
    B -->|No| D[Use standalone transaction flow]
    C --> E{Need confidence before commit?}
    D --> E
    E -->|Yes| F[Preview]
    E -->|No| G[Create transaction]
    F --> G
    G --> H[Allow for short read-after-write lag]
```

## Scenario Map

| Need | Use this guide | Main surfaces |
| --- | --- | --- |
| Submit a normal earn receipt | [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) | Transaction API, Account API |
| Check payload shape and receipt rules | [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules) | Transaction API, Account API |
| Model returns or negative receipts | [Handle Returns and Negative Receipts](/guides/usage/scenarios/handle-returns-and-negative-receipts) | Transaction API, Account API |
| Represent no-earn or partially earning receipts | [No-Earn and Partially Earning Receipts](/guides/usage/scenarios/no-earn-and-partially-earning-receipts) | Transaction API, Account API |

## Orchestration Decisions

- Only submit completed receipts.
- Use account-linked transaction flows when the purchase should affect a known loyalty account.
- Use standalone transaction flows when the receipt should be stored without account context.
- Use preview when the operator, checkout, or integration layer needs confidence before committing the write.
- Keep external transaction references stable and unique.
- Keep product identifiers consistent across channels so incentive logic stays predictable.
- Represent complete commercial receipts consistently even when the expected loyalty outcome is zero or partial earn.

## Business Rules and Failure Modes

- Receipt totals and line-item totals must reconcile.
- Product exclusions and bonus logic should not be implemented as client-side filtering of the receipt.
- Duplicate external references create duplicate-handling and double-incentivization risk.
- Event-driven persistence means a successful write may not be visible immediately everywhere.

## Related Guides

- [Transactions](/guides/key-concepts/transactions)
- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)
- [Transaction FAQ](/guides/usage/faqs/transaction-faq)
