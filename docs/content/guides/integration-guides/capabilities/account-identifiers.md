# Account Identifiers

The Account Identifiers guide covers identifier inventory and batch-management workflows for account-linked loyalty programs. Use it when you are generating pools of identifiers, checking batch status, exporting generated identifiers, or managing the lifecycle of a specific identifier. For the published contract, see the [Account Identifiers API reference](/account-identifiers).

## What This Capability Does

Use Account Identifiers when you need to:

- create identifier batches for a program or issuer
- check whether a batch has finished processing
- export the identifiers produced by one batch
- retrieve one identifier by technical ID
- terminate an identifier so it can no longer be used

Use the broader [Account Service](/guides/usage/capabilities/account-service) when the workflow is account-centric, such as attaching identifiers to an account or working with balances, memberships, and transactions around that account.

## Key Concepts

### Identifier

An identifier is the technical record behind a card, code, or similar external handle used in account-related flows.

### Identifier batch

A batch is the bulk-generation unit for identifiers. It tracks how many identifiers were requested, how many have been created, how many are already active, and whether an export file is available.

### Terminated identifier

Terminating an identifier makes it unusable for future operations. This is a lifecycle change, not a separate delete-and-forget workflow.

### Why this is separate from Account Service

The split is mostly for developer experience. Account-facing identifier routes remain in the Account API because they belong to account workflows, while identifier inventory and batch administration are easier to find under a dedicated Account Identifiers surface.

## Common Workflows

### Create a batch and monitor progress

The preferred batch-creation route is `POST /v3/identifierbatches`.

After creation:

- use the returned batch data to capture the new `batchId`
- follow up on `/identifierbatches/{batchId}` to monitor progress
- use `/identifierbatches/{batchId}/identifiers` when you need the generated identifiers as JSON or CSV

Treat batch creation as asynchronous. A successful create response means processing started, not that every generated identifier is already available.

### Export batch identifiers

Use the batch-identifiers route when operations or fulfillment processes need the generated identifiers in bulk. The route supports both JSON and CSV output depending on the requested export type.

### Retrieve or terminate one identifier

Use the identifier route when you already know the technical `identifierId` and want to inspect or terminate that record directly.

This is different from account-facing identifier workflows, where the caller usually starts from the account and not from standalone identifier inventory.

## Client-Relevant Caveats and Constraints

- Batch creation is asynchronous, so immediate reads can still show in-progress counts or incomplete export availability.
- The preferred create route is versioned as `/v3`, but follow-up status and export reads remain on unversioned `/identifierbatches...` paths.
- Terminated identifiers should be treated as no longer usable. Do not model termination as a reversible temporary flag unless your own business process explicitly supports reissuance elsewhere.
- Some identifier operations still appear under the [Account API](/account) because the gateway groups docs by consumer workflow and path shape, not strictly by backend ownership.

## Related Reference and Next Steps

- [Account Identifiers API reference](/account-identifiers) for endpoints and schemas
- [Account Service](/guides/usage/capabilities/account-service) for account-scoped identifier operations and adjacent account workflows
- [Account API reference](/account) for account-facing routes such as account identifier attachment and lock or unlock behavior
