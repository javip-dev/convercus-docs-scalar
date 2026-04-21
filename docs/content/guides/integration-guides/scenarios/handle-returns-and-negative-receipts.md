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

## Key Decisions

### Is there a difference between cancellation and return?

For loyalty rebooking, treat both as negative counterparts of a previous positive sale. The critical issue is not the commercial label but whether the return mirrors the original purchasable item setup closely enough for correct reversal logic.

### How closely should the return match the original sale?

As closely as possible. Product identifiers, discount treatment, and line-item structure should be aligned with the original positive sale so Convercus can reverse the loyalty effect correctly.

## Failure Modes and Edge Cases

- Return line items should use negative amounts.
- The returned item setup should mirror the original sale setup rather than invent a simplified reverse format.
- If discounts affected the original sale, reflect that in the returned line-item economics as well.
- Tender totals must still reconcile with the negative receipt total.

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
