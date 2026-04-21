# Reporting Service

The Reporting service is a `shared platform capability` for tenant-scoped loyalty reporting and CSV exports. The public contract is the [Reporting API reference](/report). Internally, the same codebase runs separate `analytics` and `report` roles: `analytics` populates the read model, and `report` serves the read API.

## Service or Surface Summary

The reporting surface exists to expose read models after upstream loyalty data has been synchronized into tenant databases.

Its responsibilities are:

- serve cursor-paginated report lists and CSV exports
- expose account, coupon, membership, partner, store, transaction, user, push-token, interaction-point, and news report families
- read from per-tenant PostgreSQL databases instead of querying the source services directly
- keep tenant data populated through Kafka ingestion, scheduled sync jobs, and program-level provisioning
- provide one stable reporting surface for consumers who need analytics data, not transactional ownership

This is not a single business-domain owner. It is a read-model surface over loyalty data that is owned elsewhere and projected here for reporting.

## Architecture Overview

```mermaid
flowchart LR
    Sources[Domain services and Kafka events] --> Analytics[analytics role]
    Analytics --> TenantDB[(Per-tenant PostgreSQL read models)]

    SyncJobs[Nightly sync and backfill jobs] --> Analytics
    ProgramAdmin[Program admin and tenant provisioning] --> TenantDB

    Client[Client or operator] --> Report[report role]
    Report --> TenantDB
    Report --> CSV[CSV export]
```

The architecture shape is:

- `convercus-analytics` is the codebase behind both the ingest and report roles
- the `analytics` role consumes domain events and backfill inputs, then upserts tenant read models
- the `report` role reads those tenant databases and exposes the v4 report API
- `program-admin` initializes tenant connections and helps provision tenant database access
- `sync` can schedule backfills through Kubernetes jobs when the read model needs reconciliation

## What This Surface Owns

The reporting surface owns the reporting contract and the read-model presentation of loyalty data.

What it effectively owns is:

- report-family routing and API grouping
- cursor-paginated list endpoints
- CSV export endpoints
- tenant-scoped read presentation for reporting consumers

It does not own the source-of-truth business records. It projects them for query and export use.

## Ownership and Boundaries

The operational split is:

- `analytics` role: source of truth for ingesting and synchronizing data into tenant reporting databases
- `report` role: source of truth for read-only report serving
- PostgreSQL per tenant: source of truth for the reporting read model
- Kafka event ingestion: the primary feed for ongoing read-model updates
- scheduled sync jobs: the reconciliation path for backfills and catch-up

That split matters because the reporting API is not a write surface and it is not the place where business changes originate.

## Core Entities and Read Models

### Account families

The account families cover the base account view and account-linked projections:

- account
- account balance
- account booking
- account coupon
- account coupon activations
- account identifier
- account level booking
- account snapshot
- account status level
- account user

These families are separate report views because they answer different reporting questions, even though they all hang off account context.

### Loyalty and commerce families

The loyalty families cover coupon, redemption, membership, partner, store, and transaction reporting.

These families are the right place when the consumer wants business activity and distribution analysis rather than account composition.

### Identity and engagement families

The identity families cover users and push tokens.

The engagement and content families cover interaction points, news posts, and news assignments.

These are all read-model views over upstream events, not canonical CRUD objects.

## Main Flows

### Event ingestion and read-model update

```mermaid
sequenceDiagram
    participant Upstream as Source services
    participant Kafka as Kafka topics
    participant Analytics as analytics role
    participant DB as Per-tenant PostgreSQL

    Upstream->>Kafka: publish loyalty events
    Kafka->>Analytics: ingest and parse events
    Analytics->>DB: upsert tenant read models
```

This is the primary path that keeps reporting data current. The reporting API does not invent this state locally.

### Report reads and CSV exports

```mermaid
sequenceDiagram
    participant Client
    participant Report as report role
    participant DB as Per-tenant PostgreSQL

    Client->>Report: list or export report family
    Report->>DB: query tenant read model
    DB-->>Report: paginated rows
    Report-->>Client: cursor-paginated response or CSV export
```

Most families expose a list endpoint and a matching `/export` endpoint. The export path uses the same underlying report family and filter shape, but returns CSV.

### Tenant provisioning and reconciliation

Tenant databases are created and connected through the program-admin path, and reconciliation runs through sync jobs when the read model needs catch-up or repair.

That matters operationally because reporting availability depends on tenant database readiness, not only on HTTP route presence.

## Participating Services and Repositories

### `convercus-analytics`

The reporting surface, ingest role, and tenant read models all live in this codebase.

### `program-admin`

Initializes tenant connections and helps provision tenant-specific database access.

### `sync`

Launches reconciliation jobs and backfills when the read model needs repair or catch-up.

### Kafka, MongoDB, and PostgreSQL

- Kafka is the primary event ingestion channel
- MongoDB is used by sync jobs as a source for backfill windows
- PostgreSQL is the reporting read model for each tenant

## Sync vs Async Behavior

Synchronous behavior:

- report list endpoints
- CSV export endpoints
- cursor-paginated reads against the tenant database

Asynchronous behavior:

- Kafka ingestion into the reporting model
- nightly or scheduled sync jobs
- tenant provisioning and backfill reconciliation

The practical consequence is that reporting data can lag upstream writes briefly, and the lag is part of the system design rather than an error condition.

## Failure Modes and Gotchas

- The `ROLE` environment variable must match the deployment purpose. `analytics` and `report` are separate runtime modes.
- Some report families are partner-scoped in addition to bearer-authenticated. Access is not identical across every family.
- `account-balance` does not support `recordChangedAt` sorting.
- Report reads are cursor-paginated. Do not model this surface as offset-based pagination.
- A successful export request means the CSV path started successfully, not that upstream data was freshly written.
- Stale reporting data usually means the read model is behind the source events, not that the route is broken.

## Related Specs and Adjacent Domains

- [Reporting API reference](/report) for endpoints and schemas
- [Account Service](/usage/account-service) for account-owned source behavior that feeds the reporting model
- [Coupon Service](/usage/coupon-service) for coupon-domain events and account-coupon behavior
- [Transaction Service](/usage/transaction-service) for transaction-side source behavior that appears in reporting
