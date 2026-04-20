# Push Notification Service

The Push Notification service is a `shared platform capability` for program-scoped notification reads, delivery-target inspection, and device-token registration. The public HTTP surface lives in `push-notification-service`, but the full system spans `push-notification-event-handler`, `push-notification-dispatcher`, and `push-notification-shared`. For the contract surface, see the [Push Notification API reference](/push-notification).

## Service or Surface Summary

The platform is split into three distinct responsibilities:

- `push-notification-service` is the client-facing HTTP surface for notification reads, target reads, operation aggregates, token registration, and health checks.
- `push-notification-event-handler` owns MongoDB projections and Kafka-driven synchronization for push tokens, notifications, targets, and program cleanup.
- `push-notification-dispatcher` owns delivery execution, Firebase fan-out, tracking backfill, queue administration, and worker metrics.

That separation matters because the API looks read-heavy, but the actual system is event-driven. Token writes are published to Kafka, notification delivery is executed by background jobs, and read models converge later through consumers.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> API[push-notification-service]
    API -->|push-token-event| Kafka1[(Kafka)]
    API -->|reads| Mongo1[(MongoDB projections)]

    Kafka1 --> Handler[push-notification-event-handler]
    Handler --> Mongo1
    Handler --> Firebase[Firebase topic sync]

    Dispatcher[push-notification-dispatcher] -->|BullMQ jobs| Queue[(BullMQ)]
    Queue --> Worker[Notification worker]
    Worker --> Firebase2[Firebase delivery]
    Worker -->|push-notification-event| Kafka2[(Kafka)]
    Worker -->|tracking backfill| Tracking[tracking-service]
    Kafka2 --> Handler
```

The architecture shape is:

- the API surface publishes token mutations as Kafka events instead of writing token state directly
- the event handler is the projection owner for push-token, notification, target, and program-config documents
- the dispatcher owns the long-running delivery loop, including retries, target readiness checks, open-count backfill, and invalid-token cleanup
- the shared package contains the schemas, enums, utilities, and Firebase helpers that keep the three repos aligned

## What This Domain Owns

This platform owns:

- program-scoped notification read models and target records
- device-token registration, lookup, and deletion requests
- hourly notification operation aggregates
- program-level Firebase configuration and topic synchronization
- notification dispatch jobs, delivery results, and tracking backfill

It does not own the downstream client apps, the tracking service, or the external Firebase infrastructure itself. It coordinates them.

## Ownership and Boundaries

### `push-notification-service`

This repo owns the user-facing HTTP API:

- notification list and detail reads
- target reads
- hourly operation reads
- push-token create, update, read, list, and delete commands
- service and monitoring health checks

The important boundary is that push-token mutations do not persist state here. The service validates context and publishes a Kafka event, then background consumers reconcile the token document and topic subscriptions.

### `push-notification-event-handler`

This repo is the projection and synchronization owner:

- consumes `push-token-event`, `push-notification-event`, `program`, `account-event`, and `user-event`
- persists push tokens, notifications, targets, notification events, and program config
- synchronizes Firebase topic subscriptions
- removes push tokens when upstream account or user lifecycle events imply deletion
- removes notification and token jobs when a program is deleted

### `push-notification-dispatcher`

This repo is the delivery worker and operator surface:

- consumes BullMQ jobs for notification dispatch, token-subscriber reconciliation, and tracking backfill
- sends messages through Firebase
- updates notification and target state through Kafka events
- backfills push-open counts from the tracking service
- exposes worker/admin endpoints for queue inspection and triggering

### `push-notification-shared`

This repo provides the shared contract types:

- MongoDB schema classes
- enums for status, target type, resource type, and event type
- Firebase utilities and topic helpers
- queue/topic constants

## Main Flows

### Token registration and deletion

```mermaid
sequenceDiagram
    participant Client
    participant API as push-notification-service
    participant Kafka as Kafka push-token-event
    participant Handler as push-notification-event-handler
    participant Mongo as MongoDB
    participant Firebase as Firebase

    Client->>API: PUT /pushtoken/:deviceToken
    API->>Kafka: publish CREATE_PUSHTOKEN or UPDATE_PUSHTOKEN
    Kafka->>Handler: consume token event
    Handler->>Mongo: upsert push token
    Handler->>Firebase: subscribe or resubscribe topics
    Firebase-->>Handler: topic state
    Handler-->>Mongo: persist push-token event projection
```

The key point is that token writes are event-driven. A successful API response means the event was published, not that every read model has already converged.

### Notification delivery

```mermaid
sequenceDiagram
    participant Handler as push-notification-event-handler
    participant Queue as BullMQ notification queue
    participant Worker as push-notification-dispatcher
    participant Firebase as Firebase
    participant Tracking as tracking-service

    Handler->>Queue: enqueue notification job
    Queue->>Worker: process notification
    Worker->>Firebase: send delivery batches
    Firebase-->>Worker: success and failure counts
    Worker->>Handler: publish push-notification-event updates
    Worker->>Tracking: backfill push-open counts
    Tracking-->>Worker: open counts
    Worker->>Handler: update operation and target projections
```

Delivery is intentionally asynchronous. The worker can delay execution when targets are not ready, and it can retry jobs while projections catch up.

### Program cleanup

When a program is deleted, the event handler removes queued notification and token jobs and then clears program-scoped MongoDB documents. That keeps stale jobs from continuing to dispatch after the program has been removed.

## Sync vs Async Behavior

Synchronous behavior:

- health and monitoring endpoints
- notification and target reads
- operation reads
- push-token request validation and event publication

Asynchronous or eventually consistent behavior:

- push-token persistence and topic synchronization
- notification creation, update, cancel, restore, and finish projections
- notification dispatch jobs
- target readiness delays
- push-open backfill and hourly aggregate updates

The practical consequence is that clients should not treat a token write or notification-triggering event as instantly visible everywhere. Reads converge after Kafka consumers and dispatcher jobs complete.

## Failure Modes and Gotchas

- Every non-health request expects a `program` header in the request context. The middleware bypasses only docs and health routes.
- `PUT /pushtoken/:deviceToken` is the preferred token mutation route. `POST /pushtoken/:deviceToken` remains visible but is deprecated.
- `monitoring/health` checks the dispatcher and event-handler as well as the local health service, so one healthy repo does not imply the full platform is healthy.
- Notification dispatch can pause when target projection lag is detected. The worker requeues jobs with a delay instead of failing immediately.
- Invalid push tokens are deleted through an event path, not a direct write, so deletion may lag behind the caller’s request.
- Outside `production` and `staging`, the dispatcher uses Firebase dry-run mode, so local sends exercise the path without delivering real pushes.
- `push-notification-service` can forbid token lookups when the requested target scope does not match the current program context.

## Related Specs and Adjacent Domains

- [Push Notification API reference](/push-notification): contract truth for read models, token commands, and health routes
