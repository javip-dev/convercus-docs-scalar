# No Earn Transactions Blueprint

Use this blueprint when the transaction should still be represented correctly but should not produce a normal earn outcome.

This blueprint explains the orchestration. Use the linked scenario for endpoint-level implementation guidance.

## Flow Overview

```mermaid
flowchart TD
    A[Completed receipt] --> B{Eligible for normal earn?}
    B -->|Yes| C[Use standard earn flow]
    B -->|No| D[Submit non-earning or partially earning transaction correctly]
    D --> E[Preserve full receipt context]
    E --> F[Let Convercus rules determine non-earning outcome]
```

## Scenario Map

| Need | Use this scenario | Main surfaces |
| --- | --- | --- |
| Submit receipts that may earn nothing or only partially earn | [No-Earn and Partially Earning Receipts](/guides/usage/scenarios/no-earn-and-partially-earning-receipts) | Transaction API, Account API |
| Submit a normal earn receipt | [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) | Transaction API, Account API |
| Validate receipt payload rules | [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules) | Transaction API, Account API |

## Orchestration Decisions

- Do not pre-filter receipt line items just to force the expected earn result.
- Keep the full receipt context in the submitted payload.
- Keep product identifiers and pricing consistent so exclusion logic can be applied correctly.
- Let Convercus rules determine the earn outcome.
- Treat "no earn" as a business-rule outcome, not as a reason to stop representing the retail event.

## Business Rules and Failure Modes

- Product-category exclusions and program rules can legitimately yield no earning outcome.
- Partial earning scenarios require consistent line-item detail so Convercus can differentiate eligible and ineligible parts.
- A client that pre-filters too aggressively can distort reporting and future rule behavior.

## Related Guides

- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions)
- [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules)
- [Transaction Service](/guides/usage/capabilities/transaction-service)
