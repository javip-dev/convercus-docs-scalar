# Transaction FAQ

## Which receipts should be sent to Convercus?

Send completed receipts. If the program expects Convercus to hold the transaction history, that includes receipts without an immediate loyalty connection as well.

Do not send partial-payment artifacts or commission artifacts as separate incentivizable receipts. The loyalty-relevant receipt should represent the completed purchase.

## Should the client filter out non-eligible line items before sending the receipt?

Usually no. Send the receipt as it was finalized and keep the line-item set complete. Product-level incentive exclusions or bonus logic should be driven by Convercus configuration and consistent product identifiers rather than by ad hoc client-side filtering.

## When should preview be used?

Use preview when the channel needs to validate likely outcome before publishing the transaction. That is useful for checkout review, operator support flows, and spend-sensitive scenarios.

## Why does `externalId` matter so much?

Treat it as the stable external transaction reference. Reusing the same value across different purchases creates duplicate-handling risk and can undermine double-incentivization protection.

## Why can a successful write still be missing from an immediate follow-up read?

Transaction writes are event-driven. Allow for short read-after-write lag before treating the write as failed.

## Can discounts be modeled as separate sold items?

Avoid that pattern. Keep merchandise and discount treatment consistent with the transaction model rather than adding standalone discount merchandise rows.

## What should the client do with returns or cancellations?

Model them as negative retail events with return-style line items and keep the returned item structure aligned with the original sale so Convercus can reverse the loyalty effect correctly.

## Related Capability Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Transaction API reference](/transaction)
- [Account API reference](/account)
