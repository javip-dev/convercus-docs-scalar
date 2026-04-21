# Account Identifiers

The Account Identifiers surface is a `shared platform capability` for identifier inventory, batch generation, identifier lookup, and identifier lifecycle state. It is heavily used from account-related workflows, but it is documented separately from the broader account surface because the consumer questions are different: account docs focus on account-scoped operations, while account-identifiers docs focus on identifier inventory administration and batch operations. For the published contract, see the [Account Identifiers API reference](/account-identifiers).

## Service or Surface Summary

Use this capability when the caller is managing identifiers themselves rather than working through a broader account journey.

Its primary responsibilities are:

- create identifier batches for a program or issuer
- expose batch status and batch export reads
- retrieve identifier records by technical ID
- terminate identifiers so they can no longer be used
- synchronize identifier assignment and owner-user state from account events

The primary owner is the `identifier` service. Gateway route grouping explains why some account-facing identifier operations still appear under the broader account surface.

## Architecture Overview

```mermaid
flowchart LR
    Operator[Back-office or operator client] --> Gateway[Gateway account-identifiers surface]
    Gateway --> Identifier[identifier]
    Identifier --> Mongo[MongoDB]
    Identifier --> Kafka[Kafka]
    Identifier --> ResourceStore[resourcestore-core]
    AccountCore[account-core] --> Kafka
    ProgramMeta[program and partner events] --> Kafka
    Kafka --> Identifier
```

The architecture shape is:

- `gateway` exposes the client-facing account-identifiers routes
- `identifier` owns batch creation, identifier persistence, identifier lookup, and termination state
- Kafka drives asynchronous batch processing and account-to-identifier synchronization
- `resourcestore-core` stores generated batch export files
- account and program events enrich identifier records after initial creation

## What This Capability Owns

This capability owns identifier inventory concerns that are not naturally account-centric:

- batch creation for pools of identifiers
- batch status reads and identifier export reads
- technical identifier retrieval
- identifier lifecycle state transitions such as termination
- issuer-aware identifier metadata used during batch output

It does not replace the account surface for account-scoped identifier workflows such as attaching an identifier to a specific account or lock and unlock operations exposed under `/accounts/...`.

## Ownership and Boundaries

The boundary is practical rather than purely domain-theoretical:

- `identifier` is the source of truth for identifier generation, identifier persistence, batch status, export file references, and identifier state transitions
- `account-core` is still the owner of account-scoped identifier linkage intent
- `gateway` groups routes by consumer workflow and path shape, so account-facing identifier routes remain in the account surface while identifier inventory routes live here

That means two things can be true at once:

- identifiers are still account-adjacent
- the dedicated account-identifiers surface is the better entry point for operators who manage pools of identifiers and batch outputs

## Contract-Visible Behavior vs Implementation-Backed Behavior

Contract-visible behavior from the spec:

- create identifier batches
- list and inspect identifier batches
- export identifiers from one batch as JSON or CSV
- retrieve one identifier by technical ID
- terminate one identifier

Implementation-backed behavior from repo evidence:

- `POST /v3/identifierbatches` creates the preferred client-facing batch-creation request and returns before downstream batch processing is finished
- follow-up polling and export happen on the unversioned `/identifierbatches/{batchId}` and `/identifierbatches/{batchId}/identifiers` routes exposed through the gateway
- termination changes identifier state to `TERMINATED` and emits a termination event instead of hard-deleting the record
- account events later assign identifiers to accounts and propagate owner-user IDs when membership ownership becomes known
- batch export upload is fire-and-forget, so batch creation can succeed even when the downloadable file was not stored

## Core Entities and Read Models

### Identifier

An identifier is the technical record behind a card, code, or similar external handle. It can exist before account assignment, become active on an account later, and eventually be terminated.

### IdentifierBatch

An identifier batch is the operator-facing unit of bulk creation. It tracks requested volume, created volume, active volume, timestamps, and the export file reference when one has been generated.

### ReportIdentifier

`ReportIdentifier` is the export-oriented view returned when callers fetch batch identifiers as JSON or CSV. It is optimized for batch download and operational reporting rather than account-centric reads.

### ProgramUnit

`ProgramUnit` identifies the issuer context for batch generation. It determines whether identifiers are generated for the program itself or for a partner issuer within that program.

## Main Flows

### Preferred batch creation, processing, and export

The preferred client-facing creation route is `POST /v3/identifierbatches`. The request creates the batch record, emits a batch-created event, and returns before the identifiers are fully generated and assigned.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as Gateway /v3/identifierbatches
    participant Identifier as identifier
    participant Kafka as Kafka batch stream
    participant ResourceStore as resourcestore-core

    Client->>Gateway: POST /v3/identifierbatches
    Gateway->>Identifier: forward create request
    Identifier->>Identifier: persist batch in PENDING state
    Identifier->>Kafka: publish IDENTIFIER_BATCH_CREATED
    Identifier-->>Client: return batch + Location header
    Kafka->>Identifier: consume batch-created event
    Identifier->>Identifier: generate identifiers and update counts
    Identifier->>ResourceStore: upload CSV export
    Client->>Gateway: GET /identifierbatches/{batchId}
    Client->>Gateway: GET /identifierbatches/{batchId}/identifiers
```

The important operational point is that creation success does not mean the batch is already finished.

### Identifier activation through account events

Batch creation produces identifier records, but account ownership and owner-user information can converge later.

When account-side events arrive:

- `IDENTIFIER_ADDED` assigns identifiers to the target account
- `MEMBERSHIP_ADDED` propagates owner-user IDs onto identifiers for owner memberships
- batch active counts advance as account assignment events are processed

This is why internal debugging of batch progress sometimes needs both batch records and downstream account-event visibility.

### Identifier retrieval and termination

Identifier retrieval is by technical identifier ID and excludes terminated identifiers from successful reads.

Termination marks the identifier as `TERMINATED` and publishes an identifier event. The record remains part of system history even though it is no longer usable.

## Participating Services and Repositories

### `identifier`

Primary owner of batch creation, identifier persistence, batch status updates, export generation, identifier retrieval, and termination state.

### `gateway`

Owns the published route grouping. It exposes the standalone account-identifiers surface for identifier inventory routes and keeps account-scoped identifier routes in the account surface.

### `account-core`

Produces account events that later assign identifiers to accounts and affect active-batch counts.

### `resourcestore-core`

Stores downloadable batch export files referenced by `urlFile`.

## Sync vs Async Behavior

Synchronous behavior:

- initial batch record creation
- direct batch list and batch status reads
- direct identifier retrieval by technical ID
- termination request acceptance

Asynchronous or eventually consistent behavior:

- identifier generation after batch creation
- batch count progression from created to active identifiers
- export file upload and `urlFile` availability
- account assignment and owner-user propagation after account events

The practical consequence is that callers should treat a successful batch-create response as the start of processing, not proof that export data is already complete.

## Failure Modes and Gotchas

- Batch creation is asynchronous, so immediate follow-up reads can still show `PENDING` or intermediate counts.
- Terminated identifiers are filtered out of successful identifier reads. A terminated identifier behaves differently from an active record even though the underlying record is still retained internally.
- Batch export upload is fire-and-forget and swallows upload failures in the upload path, so batch generation can appear successful even when the resource file was not stored.
- Batch progress depends on downstream identifier creation and account-assignment events, so created and active counts can diverge for a while.
- Program or partner validation happens before batch creation completes, so issuer mismatches fail early instead of creating a partially valid batch.

## Related Specs and Adjacent Domains

- [Account Identifiers API reference](/account-identifiers): contract truth for this capability
- [Account Service](/internal/account-service): adjacent guide for account-scoped identifier workflows and account composition
- [Account API reference](/account): related contract surface for account-facing identifier routes such as account attachment and lock or unlock flows
