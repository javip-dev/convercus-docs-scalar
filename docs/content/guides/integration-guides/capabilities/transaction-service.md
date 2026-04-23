# Transaction Service

The Transaction service lets clients create, preview, list, and retrieve retail transactions for a Convercus program. It rates transaction payloads, enriches reads with partner and store context when available, and uses event-driven persistence for writes. For the full contract surface, see the [Transaction API reference](/transaction).

## What This Capability Does

Use the Transaction service to:

- preview a retail transaction before committing it
- create a non-account transaction
- list transactions by external reference
- retrieve a transaction by internal id
- work with earn or pay-with-points transaction types when the route is not account-scoped
- attach a receipt image to an executed transaction

## When To Use This Surface

Use this surface when the transaction is not being submitted through a known account route, or when the integration is reading transaction history from the standalone transaction surface.

Use account-linked transaction routes through [Account Service](/guides/usage/capabilities/account-service) when a receipt should affect a specific loyalty account. The scenario guides call out the account routes explicitly where they matter.

## Main Objects This Surface Works With

- [Transaction](/guides/key-concepts/transactions): the commercial event being evaluated or stored.
- [Interaction Point](/guides/key-concepts/interaction-points): the context used to evaluate where the transaction originates.
- [Account](/guides/key-concepts/accounts): used by account-linked transaction routes, not by every standalone transaction.
- [Booking](/guides/key-concepts/bookings): the account-side point movement that can result from transaction activity.

## High-Value Workflows

### Preview before committing

Use `POST /transactions/preview` when the downstream effect should not be persisted yet. Preview runs validation and rating behavior without publishing the transaction write.

### Create a standalone transaction

Use `POST /transactions` to commit a retail transaction outside the account-scoped route family. The service rates the transaction, publishes it, and returns the resulting transaction model.

### Read back a transaction

Use `GET /transactions/{transactionId}` when you know the internal transaction id. Use `GET /transactions?externalId=...` when you only have the external transaction reference.

### Use account-linked transaction routes when the account is known

When a receipt is tied to one loyalty account, use `POST /accounts/{accountId}/transactions/preview` and `POST /accounts/{accountId}/transactions`. Those routes are covered in the Account service and scenario guides because account state changes the integration behavior.

## Client-Relevant Caveats

- Preview does not persist or publish a transaction.
- Writes are event-driven, so read-after-write visibility can lag briefly.
- Receipt images are limited to 10 MB after Base64 decoding.
- Missing partner or store projections do not fail a read; they leave enrichment incomplete.
- Pay-with-points requests can fail for account, balance, or program-policy reasons even when the request payload is valid.
- A `locked: true` response means `valueTime` is set to a future date — points are reserved but will not appear as active account balance until that date. Omitting `valueTime` avoids this state.
- If both `receiptImageData` and `receiptImageUrl` are provided in the same request, `receiptImageData` is uploaded and the URL you supplied is silently replaced by the resource URL returned by the image store.

## Related Guides and References

- [Transaction API reference](/transaction) for endpoints and schemas
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) for the recommended earn flow
- [Pay With Points](/guides/usage/scenarios/pay-with-points) for account-linked spend flows
- [Handle Returns and Negative Receipts](/guides/usage/scenarios/handle-returns-and-negative-receipts) for reversal modeling
- [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules) for the compact payload checklist
- [Account Service](/guides/usage/capabilities/account-service) when the transaction flow needs account context
