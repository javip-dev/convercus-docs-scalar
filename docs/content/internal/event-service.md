# Event Service

The event service is the historical audit trail API for Convercus programs. It owns read-only timelines for account-user interactions, coupon lifecycle, news content, workflow execution, and legacy membership or user events. The service is backed exclusively by MongoDB and exposes paginated query endpoints for each event domain. It does not write any data itself — that responsibility belongs to the [Kafka Batch Handler](/internal/kafka-batch-handler), which consumes domain events from Kafka and materialises them into the MongoDB collections this service reads. The primary consumers are the Convercus back office, compliance workflows, and any integration that needs a durable audit trail for a given account, membership, or resource.

## Service or Surface Summary

The event service exists to:

- return paginated account-user event history filtered by userId, accountId, or membershipId
- expose coupon event history by couponId
- expose news event history by newsId
- expose workflow event history by workflowId
- provide a legacy compatibility endpoint for raw membership and user event lookups
- enforce program-scoped isolation so that each query only returns events for the authenticated program context

The service is purely read-only. No endpoint writes, mutates, or deletes event documents. All write paths are external.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or gateway] --> API[Event controllers]

    API --> UserCtrl[UserController]
    API --> CouponCtrl[CouponController]
    API --> NewsCtrl[NewsController]
    API --> LegacyCtrl[LegacyController]

    UserCtrl --> UserSvc[UserService]
    CouponCtrl --> CouponSvc[CouponService]
    NewsCtrl --> NewsSvc[NewsService]
    LegacyCtrl --> LegacySvc[LegacyService]

    UserSvc --> Mongo[(MongoDB\naccountUserEvents)]
    CouponSvc --> Mongo2[(MongoDB\ncouponEvent)]
    NewsSvc --> Mongo3[(MongoDB\nnewsEvent)]
    LegacySvc --> Mongo4[(MongoDB\naccountUserEvents)]

    KBH[kafka-batch-handler] -->|writes| Mongo
    KBH -->|writes| Mongo2
    KBH -->|writes| Mongo3
```

The middleware layer deserialises request headers into a typed `Context` object before the request reaches any controller. The `AuthGuard` then gates every non-legacy route on the presence of a populated `context.program` value.

## What This Domain Owns

This domain owns:

- read access to the `accountUserEvents` MongoDB collection
- read access to the `couponEvent` MongoDB collection
- read access to the `newsEvent` MongoDB collection
- the legacy compatibility routes that query `accountUserEvents` by `membershipEventType` or `userEventType` fields

This domain does not own:

- the write path for any event collection — [kafka-batch-handler](/internal/kafka-batch-handler) writes all records
- account, membership, coupon, news, or workflow business logic — those live in their respective services
- authentication token validation — the guard only checks that a program value is present in context, not the token itself

## Core Entities or Read Models

| Collection | Module | What it represents |
|---|---|---|
| `accountUserEvents` | `UserModule` | All account and user lifecycle events scoped to a program: user creation, credential changes, membership changes, account merges, identifier mutations, fraud flags, and status-level changes. |
| `couponEvent` | `CouponModule` | Lifecycle events for a single coupon instance, scoped to a program and identified by `couponId`. |
| `newsEvent` | `NewsModule` | Interaction or lifecycle events for a news item, matched on `subject._id` rather than a top-level id field. |
| `accountUserEvents` (legacy view) | `LegacyModule` | The same `accountUserEvents` collection queried through the presence of `membershipEventType` or `userEventType` fields, sorted ascending by `createdAt` and returned without pagination. |

The workflow event history described in the API surface (`events/workflows/:workflowId`) is planned against a dedicated collection filtered by `subject._id` or `subject.workflowId`. That module is not present in the current codebase and is covered here for completeness as part of the planned public surface.

## Main Flows

### Account-User Event History (v1 and v2)

**v1 endpoint:** `GET /event-service/events/account-user`

**v2 endpoint:** `GET /event-service/v2/events/account-user`

**Key query parameters:**

| Parameter | Type | Notes |
|---|---|---|
| `userId` | string | At least one of userId, accountId, or membershipId is required. |
| `accountId` | string | At least one of userId, accountId, or membershipId is required. |
| `membershipId` | string | At least one of userId, accountId, or membershipId is required. |
| `eventType` | enum array | Filters to one or more `AccountUserEventType` values. |
| `fromDate` | ISO date string | Lower bound on `createdAt`. |
| `toDate` | ISO date string | Upper bound on `createdAt`. |
| `createdByUsername` | string array | Filters by the `userName` field on the event record. |
| `createdByUserId` | string array | Also resolved against `userName` on the event record. |
| `orderBy` | string | Sort field, default `createdAt`. |
| `order` | `asc` or `desc` | Sort direction, default `desc`. |
| `page` | int | 1-based page number. |
| `limit` | int (1–200) | Page size, default 20. |

**What it returns:** A paginated `SearchResponse` envelope with `data`, `count`, `page`, `pageCount`, and `total` fields. Each item in `data` is a discriminated union of typed event DTOs.

**Supported event types** (from `AccountUserEventType`):

`USER_CHANGED`, `USER_CREATED`, `REGISTRATIONDATA_CREATED`, `REGISTRATIONDATA_DELETED`, `CREDENTIALS_CHANGED`, `CREDENTIALS_CREATED`, `NEW_PASSWORD_REQUESTED`, `NEW_REGISTRATION_REQUEST`, `MEMBERSHIP_CHANGED`, `MEMBERSHIP_CREATED`, `MEMBERSHIP_OPTINS_CHANGED`, `MEMBERSHIP_TERMINATED`, `MEMBERSHIP_REMOVED`, `ACCOUNT_CREATED`, `ACCOUNT_MERGED`, `ACCOUNT_TERMINATED`, `FRAUD_ADDED`, `FRAUD_DELETED`, `IDENTIFIER_ADDED`, `IDENTIFIER_MERGED`, `IDENTIFIER_REMOVED`, `IDENTIFIER_UPDATED`, `ACCOUNT_STATUS_LEVEL_CHANGED`

**Behavioral notes:**

- The request is rejected with `400 MISSING_USER_ACCOUNT_MEMBERSHIP` if none of `userId`, `accountId`, or `membershipId` is provided.
- When `userId` or `accountId` are combined with `membershipId`, the filter builds an `$and` clause joining an `$or` of the identity fields with an `$or` for `membershipId`.
- The v2 surface adds normalised `eventType` and `subject` fields and enforces stable sort by `createdAt` and `_id`.
- The MongoDB aggregation pipeline uses `allowDiskUse(true)` to handle large datasets without hitting the in-memory sort limit.
- Indexed fields on `accountUserEvents`: `membershipId`, `userId`, `accountId`, `program`, `userName`, `createdAt`, `eventType`.

### Coupon Event History

**Endpoint:** `GET /event-service/events/coupons/:couponId`

**Key query parameters:** All base `SearchSettings` fields apply — `fromDate`, `toDate`, `createdByUsername`, `createdByUserId`, `orderBy`, `order`, `page`, `limit`. There are no coupon-specific filter extensions beyond the path parameter.

**What it returns:** A paginated `SearchResponse<CouponEventDto>` of events from the `couponEvent` collection scoped to the supplied `couponId` and the request program.

**Behavioral notes:**

- The filter matches `{ couponId, program: context.program }` so cross-program reads are not possible.
- Indexed fields on `couponEvent`: `couponId`, `program`, `createdAt`, `userName`, `eventType`.

### News Event History

**Endpoint:** `GET /event-service/events/news/:newsId`

**Key query parameters:** Same base `SearchSettings` fields as coupon. No news-specific extensions.

**What it returns:** A paginated `SearchResponse<NewsEventDto>` of events from the `newsEvent` collection for the given news item and program.

**Behavioral notes:**

- The filter matches on `subject._id` rather than a top-level `newsId` field. The path parameter is mapped to `subject._id` internally.
- `createdByUsername` and `createdByUserId` are resolved to separate fields (`userName` and `userId` respectively) rather than both being collapsed into `userName` as in the account-user path. This is because `NewsService.paginate` passes `separatedUserFields: true` to the query builder.
- Indexed fields on `newsEvent`: `subject._id`, `userId`, `program`, `createdAt`, `userName`, `eventType`.

### Workflow Event History

**Endpoint:** `GET /event-service/events/workflows/:workflowId`

**Key query parameters:** Standard pagination and date range parameters from `SearchSettings`.

**What it returns:** Paginated workflow event history filtered by `workflowId` matched against `subject._id` or `subject.workflowId` in the event document.

**Behavioral notes:**

- This module is part of the documented API surface but is not yet present in the current `master` codebase. The endpoint shape and filter strategy are derived from the KB specification.
- The dual-field match (`subject._id` or `subject.workflowId`) mirrors the pattern used in `newsEvent` lookups where resource identity is nested in a `subject` sub-document.
- For context on what workflow events look like at the producer side, see [Workflow Service](/internal/workflow-service).

### Legacy Membership and User Events

**Endpoints:**

- `GET /event-service/legacy/events/memberships/:membershipId`
- `GET /event-service/legacy/events/users/:userId`

**What it returns:**

- The membership endpoint returns all documents from `accountUserEvents` where `program` and `membershipId` match and `membershipEventType` exists, sorted ascending by `createdAt`.
- The user endpoint returns all matching documents where `userEventType` exists, projecting only `_id`, `userEventType`, and `createdAt`, sorted ascending by `createdAt`.

**Behavioral notes:**

- These routes are decorated with `@ApiExcludeController()` and do not appear in Swagger.
- They do not use `AuthGuard`. The program value is read directly from the `program` request header rather than from the middleware-populated context object.
- There is no pagination. The queries return all matching documents in a single response.
- The legacy module reads the same `accountUserEvents` collection as `UserModule` but uses the presence of `membershipEventType` or `userEventType` fields to distinguish legacy event shapes from modern `AccountUserEvent` documents.
- Indexed fields used: `userId`, `accountId`, `membershipId`, `createdAt`, `membershipEventType`, `userEventType`.

## Authentication and Program Context

Program context is resolved by `ContextMiddleware`, which runs on every request before guards are evaluated. It reads a set of well-known request headers and populates `request.context`:

| Header | Context field |
|---|---|
| `program` | `context.program` |
| `user-id` | `context.userId` |
| `account-id` | `context.accountId` |
| `partner-id` | `context.partnerId` |
| `interaction-id` | `context.interactionId` |
| `roles` | `context.roles` (comma-separated split) |
| `username` | `context.username` |

The `AuthGuard` on all standard routes checks only that `context.program` is a truthy value. It does not validate a JWT or bearer token directly. This means the Swagger `@ApiBearerAuth()` annotation is misleading — the guard accepts any request that arrives with a non-empty program header, regardless of the bearer token's content or presence.

The legacy endpoints bypass this entirely. `LegacyController` reads the `program` header directly from the Express request and passes it into the service as a plain string. There is no guard at all on those routes.

## Sync vs Async Behavior

The event service is a pure read API. Every request is synchronous:

- context is resolved synchronously by middleware
- the guard check is synchronous
- MongoDB queries are awaited per-request with no background processing, caching, or queuing

There is no asynchronous or event-driven behavior in this service. There is no Kafka consumer, no BullMQ queue, no Redis cache, and no outbound HTTP.

All writes to the event collections happen outside this service entirely. The [Kafka Batch Handler](/internal/kafka-batch-handler) is the exclusive writer. It consumes domain events from Kafka topics and upserts or inserts records into the MongoDB collections that this service reads. Any delay between a domain event occurring and it appearing in query results is a function of the kafka-batch-handler processing lag, not this service.

## Failure Modes and Gotchas

- **The auth guard only checks for a program value, not a real token.** Swagger advertises bearer auth, but a request with `Authorization: Bearer invalid` and a valid `program` header will pass the guard. The actual token-based authentication is enforced upstream by the gateway.

- **Legacy endpoints have no guard at all.** `GET /event-service/legacy/events/memberships/:membershipId` and `GET /event-service/legacy/events/users/:userId` read the `program` header directly and perform no authentication check. They are excluded from Swagger documentation and should not be exposed externally.

- **The README is the default Nest starter.** It does not describe the service's real routes, environment variables, or MongoDB setup. Use this document and the source code directly for onboarding.

- **News events filter on `subject._id`, not a top-level field.** Passing a `newsId` that does not match the `subject._id` path in the stored document will return zero results silently. Confirm the stored field path before debugging empty responses on the news endpoint.

- **Legacy queries are unbounded.** There is no pagination on legacy endpoints. For programs with large event histories, a single membership or user lookup can return a very large payload.

- **MongoDB `readPreference` is `secondaryPreferred`.** The service is configured to prefer secondary replicas for all reads. This can introduce slight replication lag between a kafka-batch-handler write and the event appearing in a query result, even within the same program.

- **The `allowDiskUse(true)` flag is set on aggregation pipelines.** This is a safeguard for large datasets but it also signals that some queries are sorting more data than fits in MongoDB's default 100 MB in-memory sort limit. Compound indexes on `createdAt` and the primary filter fields should be monitored.

## Related Specs and Adjacent Domains

- [Kafka Batch Handler](/internal/kafka-batch-handler) — writes all event data this service reads
- [Account Service](/internal/account-service) — source domain for account-user events
- [Coupon Service](/internal/coupon-service) — source domain for coupon events
- [Newsfeed Service](/internal/newsfeed-service) — source domain for news events
- [Workflow Service](/internal/workflow-service) — source domain for workflow events
- [User Service](/internal/user-service) — source domain for user lifecycle events
- [Reporting Service](/internal/reporting-service) — adjacent read-side service for aggregated reporting data
- [Search Service](/internal/search-service) — adjacent read-side service for account and membership search
