# No-Earn and Partially Earning Receipts

## What This Scenario Covers

Use this page when a completed receipt should still be represented in Convercus but should produce no earn or only partial earn because of program rules, product exclusions, payment or tender rules, or campaign configuration.

This scenario focuses on preserving the full commercial receipt while letting Convercus decide the final loyalty outcome.

## When To Use It

Use this scenario when:

- a completed receipt is valid retail activity but should not earn points
- only some line items should contribute to earn
- product, category, tender, or program rules determine whether earn is zero or partial
- a client needs to verify the expected no-earn or partial-earn result before committing the transaction

Do not use this scenario for partial payments, commission artifacts, or other operational records that are not the final completed receipt.

## Actors and Inputs

- completed receipt
- program and interaction context
- account or identifier when the receipt is loyalty-connected
- stable external transaction reference
- full line-item, tender, product identifier, and total information
- expected rule context when the client wants to preview the outcome

## Recommended Flow

```mermaid
flowchart TD
    A[Completed receipt] --> B{Should receipt be represented in Convercus?}
    B -->|No| C[Do not submit operational artifact]
    B -->|Yes| D[Submit full finalized receipt]
    D --> E[Keep eligible and ineligible items in payload]
    E --> F[Let Convercus rules evaluate earn outcome]
    F --> G{Need confidence before commit?}
    G -->|Yes| H[Preview]
    G -->|No| I[Create transaction]
    H --> I
```

Recommended order:

1. Submit only completed receipts.
2. Do not send partial-payment or commission artifacts as separate earnable receipts.
3. Keep the full printed item set in the payload.
4. Do not strip excluded products client-side.
5. Keep product identifiers consistent so Convercus rules can determine earn or no-earn.
6. Preview when the client needs to verify expected no-earn or partial-earn outcome.
7. Commit through the same transaction surfaces used by normal earn flows.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Preview standalone no-earn or partial-earn receipt | `POST /transactions/preview` | Include full receipt context, `EARNTRANSACTION`, total `amount`, all relevant line items, product identifiers, and tender items. |
| 2 | Create standalone no-earn or partial-earn receipt | `POST /transactions` | Use when the receipt should be stored without account context. Do not remove ineligible items just to match expected earn. |
| 3 | Preview account-linked no-earn or partial-earn receipt | `POST /accounts/{accountId}/transactions/preview` | Use when the receipt belongs to a known loyalty account and the expected outcome should be verified before commit. |
| 4 | Create account-linked no-earn or partial-earn receipt | `POST /accounts/{accountId}/transactions` | Commit the account-linked receipt and let Convercus rules determine final earn outcome. |
| 5 | Read transaction after submission | `GET /transactions?externalId=...` or `GET /transactions/{transactionId}` | Use for reconciliation and support. |

## Key Decisions

### Should no-earn receipts be sent?

Send completed receipts when the program expects Convercus to hold transaction history or apply rule-based incentive decisions. Do not send operational artifacts that are not the final commercial receipt.

### Should the client remove ineligible items?

No. Keep the full finalized receipt and let Convercus rules decide which parts earn. Client-side filtering can distort reporting, rule evaluation, and future support analysis.

### Is no earn an error?

No. A no-earn result can be the correct business outcome for a structurally valid transaction.

## Failure Modes and Edge Cases

- Pre-filtering items client-side can distort reporting and rule evaluation.
- Partial-payment receipts can create duplicate or misleading transaction records.
- Inconsistent product identifiers can make eligible and ineligible item handling unpredictable.
- Treating no earn as an API error can cause unnecessary retries or duplicate submissions.
- Discounts should not be modeled as merchandise line items.
- Different `externalId` values for the same real receipt create duplicate-handling risk.

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
