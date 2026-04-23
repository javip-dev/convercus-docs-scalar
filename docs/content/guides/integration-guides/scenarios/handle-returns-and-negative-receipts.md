# Handle Returns and Negative Receipts

## What This Scenario Covers

Use this page when a prior sale is being negated through a return, cancellation, or other negative retail event that should reverse its loyalty effect.

## When To Use It

Use this scenario when:

- items are returned after an earlier earn flow
- a full or partial sale needs to be reversed
- the channel needs Convercus to rebook loyalty outcome consistently

## Actors and Inputs

- original sale context if available
- returned items and their amounts
- account or identifier when the return is loyalty-connected
- consistent product and pricing information

## Recommended Flow

```mermaid
flowchart TD
    A[Negative retail event] --> B[Model returned items as RETURN line items]
    B --> C[Reuse the same product and pricing logic as original sale]
    C --> D[Make returned amounts negative]
    D --> E[Validate receipt totals and tender totals]
    E --> F[Preview if reconciliation is uncertain]
    F --> G[Create transaction]
```

Recommended order:

1. Identify whether the return is account-linked.
2. Mirror the original sale structure as closely as possible.
3. Mark returned line items as `RETURN`.
4. Make returned amounts negative.
5. Reconcile receipt totals and tender totals.
6. Preview if the reversal effect is uncertain.
7. Submit through the standalone or account-linked transaction endpoint.
8. Keep the external reference stable and traceable to the source return.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Preview standalone return | `POST /transactions/preview` | Use when no loyalty account is attached. Include negative receipt economics, `lineItems.type = RETURN`, product identifiers, totals, and optional original-sale linkage. |
| 2 | Create standalone return | `POST /transactions` | Commit the negative receipt once totals and line items reconcile. Keep `externalId` stable and unique for the return. |
| 3 | Preview account-linked return | `POST /accounts/{accountId}/transactions/preview` | Use when the return should reverse loyalty effect for a known account. Include `accountId`, `externalId`, returned line items, and negative amounts. |
| 4 | Create account-linked return | `POST /accounts/{accountId}/transactions` | Commit the return for the account. Allow short read-after-write lag before all account views reflect the reversal. |
| 5 | Read transaction after submission | `GET /transactions?externalId=...` or `GET /transactions/{transactionId}` | Use the same external reference or returned transaction id for reconciliation and support. |

## Key Decisions

### Is there a difference between cancellation and return?

For loyalty rebooking, treat both as negative counterparts of a previous positive sale. The critical issue is not the commercial label but whether the return mirrors the original purchasable item setup closely enough for correct reversal logic.

### How closely should the return match the original sale?

As closely as possible. Product identifiers, discount treatment, and line-item structure should be aligned with the original positive sale so Convercus can reverse the loyalty effect correctly.

## Failure Modes and Edge Cases

- Line-item sign mistakes can turn a reversal into another positive sale.
- Tender totals must still reconcile with the negative receipt total.
- Product identifier mismatches can prevent Convercus from matching the return to the same rule context as the original sale.
- Submitting an account-linked return through the standalone path can store the receipt without reversing the account effect.
- Return line items should use negative amounts.
- The returned item setup should mirror the original sale setup rather than invent a simplified reverse format.
- If discounts affected the original sale, reflect that in the returned line-item economics as well.

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
