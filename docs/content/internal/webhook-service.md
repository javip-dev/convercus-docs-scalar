# Webhook Service

The Webhook Service is a shared platform capability for outbound webhook configuration and delivery. The public API at [Webhook API reference](/webhooks) lets programs define subscriptions, inspect the event catalog, review delivery outcomes, and bootstrap the Convercus Analytics integration. The implementation is split across `webhook-service`, `webhook-event-handler`, `webhook-dispatcher`, and `webhook-shared`.

## Service or Surface Summary

- `webhook-service` exposes the program-scoped API surface and publishes webhook configuration changes to Kafka.
- `webhook-event-handler` is the state owner. It consumes configuration and domain-event topics, materializes `ActionConfig`, `Action`, `History`, and `Operation` records, and manages BullMQ queues.
- `webhook-dispatcher` performs the actual HTTP delivery work, evaluates retry behavior, and publishes delivery outcome events.
- `webhook-shared` provides the canonical schemas and enums used by all webhook services.

## Architecture Overview

```mermaid
flowchart LR
    Client[Program manager or operator] --> API[webhook-service]
    API -->|webhook-config-event| ConfigTopic[(Kafka webhook-config-event)]
    ConfigTopic --> Handler[webhook-event-handler]
    Handler --> Mongo[(MongoDB materialized views)]
    Handler --> Redis[(Redis cache and BullMQ)]
    Handler -->|webhook-event / webhook-event-nonpriority| Queue[Per-config BullMQ queue]
    Queue --> Dispatcher[webhook-dispatcher]
    Dispatcher --> Target[Customer endpoint]
    Dispatcher -->|webhook-done-event / webhook-retry-N-event / webhook-retry-failed-event| ResultTopics[(Kafka outcome topics)]
    ResultTopics --> Handler
    Shared[webhook-shared] -. schemas and enums .- API
    Shared -. schemas and enums .- Handler
    Shared -. schemas and enums .- Dispatcher
```

The important shape is that the API service does not own the full write path by itself. Configuration changes are published to Kafka, then the event-handler service persists the materialized view and reconciles the queue layer that the dispatcher consumes.

## Ownership And Boundaries

`webhook-service` owns the command and read surface for the webhook domain:

- webhook subscription CRUD and queue controls
- delivery action and delivery history reads
- event catalog reads and domain-type discovery
- Convercus Analytics bundle generation
- aggregated operations reads

`webhook-event-handler` owns the durable state and queue lifecycle:

- it consumes loyalty-domain events plus webhook-config events
- it creates, updates, pauses, resumes, empties, and deletes BullMQ queues
- it materializes delivery actions, history rows, and daily operation aggregates
- it handles `PROGRAM_DELETED` cleanup for the full program scope

`webhook-dispatcher` owns the delivery attempt itself:

- it reads BullMQ jobs per action-config
- it posts payloads to the target URL with HTTP timeouts
- it emits success and retry outcome topics back to Kafka

`webhook-shared` owns the canonical data model. The services all use the same UUID-based schemas and enums, which keeps the API and workers aligned.

## Main Flows

### Configure A Subscription

Creating, updating, or deleting an `ActionConfig` in `webhook-service` validates the catalog input, then publishes a `webhook-config-event`. The event-handler consumes that event, persists the materialized subscription, refreshes cache entries, and creates or tears down the matching BullMQ queue.

### Deliver A Matching Event

When a loyalty-domain event matches an active subscription, the event-handler creates an `Action` record and enqueues a BullMQ job. The dispatcher consumes that job, posts the webhook to the customer endpoint, and publishes the result to `webhook-done-event`, `webhook-retry-N-event`, or `webhook-retry-failed-event`.

```mermaid
sequenceDiagram
    participant Client
    participant API as webhook-service
    participant Handler as webhook-event-handler
    participant Dispatcher as webhook-dispatcher
    participant Target as customer endpoint

    Client->>API: create or update subscription
    API-->>Handler: publish webhook-config-event
    Handler->>Handler: persist config and manage queue

    Note over Handler,Dispatcher: later, a matching domain event arrives
    Handler->>Dispatcher: enqueue Action in BullMQ
    Dispatcher->>Target: HTTP POST

    alt delivery succeeds
        Dispatcher-->>Handler: webhook-done-event
    else delivery fails
        Dispatcher-->>Handler: webhook-retry-N-event or webhook-retry-failed-event
    end
```

### Retry And Cleanup

Subscription-level retry republishes failed actions in batches, while single-action retry republishes one failed action back onto the priority delivery topic. Program cleanup is fire-and-forget: when a `PROGRAM_DELETED` event arrives, the handler removes the program-scoped configs, actions, history, and operations records asynchronously.

## Sync Vs Async Behavior

- Subscription mutations are accepted synchronously, but the durable state converges asynchronously through Kafka and the event-handler.
- Delivery execution is always asynchronous. The API does not post webhooks directly.
- Reporting collections are materialized from the event stream and can lag the API response during reconciliation.
- Event catalog reads are synchronous, but the catalog itself is seeded from `event.data.json` at startup rather than from client writes.

## Failure Modes And Gotchas

- The analytics delete route keeps the historical `concercus` spelling in the contract, so route matching must use the published path exactly.
- Subscription changes may not be visible immediately after a write because the handler persists the state after the Kafka event is consumed.
- The retry policy uses delayed retry topics, so a failed webhook is not retried in place.
- The event catalog is static. Adding a new supported domain event requires updating the seed data and redeploying.
- All schema identifiers are UUID strings, not ObjectIds, which matters when you debug Mongo queries or external joins.

## Related Specs And Adjacent Domains

- [Webhook API reference](/webhooks) for the contract surface
