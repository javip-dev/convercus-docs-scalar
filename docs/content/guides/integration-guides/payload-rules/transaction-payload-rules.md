# Transaction Payload Rules

Use this page as a compact checklist for receipt data that is easy to get wrong. For the full payload contract, use the [Transaction API reference](/transaction) and [Account API reference](/account).

## Receipt-Level Rules

- Send completed receipts, not partial payment artifacts.
- Treat `externalId` as the stable external transaction reference and keep it unique per real purchase.
- Keep the total receipt `amount` consistent with the economics represented by the line items.
- Use real currency values for monetary amounts rather than loyalty-point counts disguised as currency.

## Line-Item Rules

- Send the finalized set of printed retail items rather than client-side filtered "eligible only" items.
- Keep product identifiers stable and consistent across the program because incentive logic can depend on them.
- Do not model discounts as separate merchandise line items.
- For returned items, mirror the structure of the original positive sale as closely as possible.
- Return line-item amounts should be negative.

## Tender Rules

- Tender amounts should reconcile to the total receipt amount.
- If a payment method represents loyalty-backed value, still express the monetary amount in currency terms expected by the contract.

## Validation Rules Before Submission

Check these before the request leaves your system:

- totals reconcile
- external reference is stable and unique
- product identifiers use the expected program-wide mapping
- return lines reuse the original sale logic
- optional enrichment data is internally consistent if provided

## Failure Patterns To Avoid

- sending the same purchase more than once under different interpretations
- sending incomplete or partial payment artifacts as full receipts
- flipping signs incorrectly on returns
- inventing simplified return item structure that no longer matches the original sale
- using inconsistent item identifiers across channels

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
