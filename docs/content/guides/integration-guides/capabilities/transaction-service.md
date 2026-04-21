# Transaction Service

The Transaction service lets clients create, preview, list, and retrieve retail transactions for a Convercus program. It rates transactions, enriches reads with partner and store context when available, and uses event-driven persistence for writes. For the full contract surface, see the [Transaction API reference](/transaction).

## What This Capability Does

Use the Transaction service when you need to:

- create a retail transaction
- preview a transaction before committing it
- list transactions by external reference
- retrieve a transaction by id
- work with earn or pay-with-points transaction types
- attach a receipt image to an executed transaction

## Key Concepts

### Preview versus create

Preview runs the same validation and rating path as create, but it stops before the event is published. Use it when you want to check the outcome without persisting anything.

### Transaction type

The service supports two transaction modes:

- `EARNTRANSACTION` for a standard earn flow
- `PAYWITHPOINTSTRANSACTION` for a pay-with-points flow

Pay-with-points requests have extra account and balance checks, so they can fail for business reasons even when the request shape is valid.

### External reference

`externalId` is the filter used by the list endpoint. Treat it as the external transaction reference, not as the internal `transactionId`.

### Program and interaction context

Requests are evaluated in a program and interaction-point context. That context is what lets the service resolve partner/store enrichment and apply the correct rating rules.

## Common Workflows

### Create a transaction

Use `POST /transactions` when you want to commit a retail transaction. The service rates the transaction, publishes it, and returns the resulting transaction model.

If you include a receipt image, it is uploaded as part of the executed flow. Large images are rejected before publication.

### Preview first

Use `POST /transactions/preview` when the downstream effect should not be committed yet. This is the safest way to validate a transaction before triggering the write path.

### Read back a transaction

Use `GET /transactions/{transactionId}` when you already know the internal id. Use `GET /transactions?externalId=...` when you only have the external reference.

The response may include partner and store details when those ids can be resolved from the current program projection.

## Client-Relevant Caveats and Constraints

- Preview does not persist or publish a transaction.
- Writes are event-driven, so read-after-write visibility can lag briefly.
- Receipt images are limited to 10 MB after Base64 decoding.
- Missing partner or store projections do not fail a read; they simply leave enrichment incomplete.
- Pay-with-points requests can fail for account, balance, or program-policy reasons even when the request payload is valid.

## Related Reference and Next Steps

- [Transaction API reference](/transaction) for endpoints and schemas
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) for the recommended earn flow
- [Handle Returns and Negative Receipts](/guides/usage/scenarios/handle-returns-and-negative-receipts) for reversal modeling
- [Transaction Payload Rules](/guides/usage/payload-rules/transaction-payload-rules) for the compact payload checklist
- [Account Service](/guides/usage/capabilities/account-service) when the transaction flow needs account context
- [Rule Engine](/guides/usage/capabilities/rule-engine) when coupon or eligibility rules affect the outcome
