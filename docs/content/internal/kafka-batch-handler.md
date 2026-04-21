# Kafka Batch Handler

`kafka-batch-handler-core` is the platform-wide Kafka event persistence layer for Convercus. It sits between every domain-event producer and their matching MongoDB databases, consuming raw JSON messages from roughly 25 topics in batch mode, deserialising each into the correct domain model, and bulk-inserting the results. After persistence it runs a suite of post-processors that trigger downstream reactions: account snapshot requests, point reservation unlocks, status-level recalculations, and user data anonymisation. The service is infrastructure-facing and has no HTTP API; every interaction goes through Kafka and MongoDB.

## Service or Surface Summary

The batch handler exists to:

- consume domain events from all active Convercus Kafka topics in high-throughput batch mode
- route each event batch to the correct MongoDB database via a runtime-resolved template registry
- deduplicate inserts and route unrecoverable messages to a shared dead-letter topic
- maintain a separate account-history log for a defined subset of account lifecycle events
- trigger account snapshot requests after any account event is stored
- unlock point reservations after `BOOKING_ADDED` events are persisted
- kick off status-level recalculation after `ACCOUNT_CREATED` and `LEVEL_BOOKING_ADDED` events
- anonymise all prior user events when a `USER_DELETED` event is processed

There is no public API. The service is a pure Kafka consumer and MongoDB writer with selective Kafka producer capability for post-processor reactions.

## Architecture Overview

```mermaid
flowchart LR
    subgraph Inbound topics
        T1[account-event]
        T2[transaction-event]
        T3[user-event]
        T4[coupon-event]
        T5[membership-event]
        T6[workflow-event]
        T7[push-notification-event]
        T8[... ~18 more topics]
    end

    subgraph kafka-batch-handler-core
        EL[EventListener beans\nSpring Cloud Stream]
        EH[EventHandler\nbatch grouping + dedup]
        PPL[Post-Processor layer]
    end

    subgraph MongoDB databases
        DB1[(events)]
        DB2[(account)]
        DB3[(enduser / user)]
        DB4[(membership)]
        DB5[(transaction)]
        DB6[(coupon)]
        DB7[(notifications)]
        DB8[(... 7 more DBs)]
    end

    subgraph Outbound topics
        O1[account-snapshot-event]
        O2[account-points-reservation-event]
        O3[account-event\nstatus-level trigger]
        O4[kafka-batch-failed-event\nDLT]
    end

    T1 & T2 & T3 & T4 & T5 & T6 & T7 & T8 --> EL
    EL --> EH
    EH --> DB1 & DB2 & DB3 & DB4 & DB5 & DB6 & DB7 & DB8
    EH --> PPL
    PPL --> O1
    PPL --> O2
    PPL --> O3
    EH --> O4
```

The structural shape is:

- `EventListener` holds all `@Bean Consumer` functions bound to Kafka topics via Spring Cloud Stream. Consumers are started manually after the application context is fully ready.
- `EventHandler` is the core pipeline: it groups messages by event type, resolves the right `ReactiveMongoTemplate` via `ReactiveMongoTemplateResolver`, deserialises to the matching `DomainEvent` subclass, filters via `PersistEventFilter`, and bulk-inserts. On `DuplicateKeyException` it falls back to a selective insert of only new IDs.
- `PostProcessor` implementations run after successful persistence and produce reactive side-effects onto Kafka.

## What This Domain Owns

This domain owns:

- the canonical persistence of all Convercus domain events into their respective MongoDB databases
- the account-history log (`accountUserEvents` collection) for selected lifecycle event types
- the account snapshot trigger pipeline that emits `ACCOUNT_SNAPSHOT_REQUESTED` after every account event
- the point reservation unlock pipeline that emits `PointReservationEvent` after `BOOKING_ADDED`
- the status-level recalculation trigger that emits `ACCOUNT_STATUS_LEVEL_CHANGE_REQUESTED`
- the user anonymisation pipeline that scrubs `subject` fields on `USER_DELETED`
- dead-letter routing to `kafka-batch-failed-event` for unrecoverable messages

This domain does not own the business logic or data model of any of the upstream events it stores. It does not serve event data back over HTTP. It does not own the downstream services that act on its outbound Kafka messages; account snapshot generation, point reservation processing, and status-level recalculation all live in their respective services.

## Main Flows

### Batch Event Persistence

Each Spring Cloud Stream `Consumer` function is bound to one Kafka topic and receives a list of up to 10,000 raw JSON messages per poll cycle. The `EventHandler` then:

1. groups messages by event type
2. resolves the correct `ReactiveMongoTemplate` from `ReactiveMongoTemplateResolver` based on the domain
3. deserialises each message into the appropriate `DomainEvent` subclass
4. applies `PersistEventFilter` to drop events that should not be stored (see Failure Modes)
5. bulk-inserts the remaining batch
6. on `DuplicateKeyException`, fetches already-stored IDs and inserts only the new ones
7. if the whole batch fails, retries each message individually
8. routes individual messages that still fail to `kafka-batch-failed-event` using the original partition number

```mermaid
sequenceDiagram
    participant Kafka
    participant EL as EventListener
    participant EH as EventHandler
    participant Filter as PersistEventFilter
    participant Mongo as ReactiveMongoTemplate
    participant DLT as kafka-batch-failed-event

    Kafka->>EL: batch of up to 10,000 messages
    EL->>EH: handle(batch)
    EH->>EH: group by event type
    EH->>Filter: filter events to persist
    Filter-->>EH: filtered batch
    EH->>Mongo: bulkInsert(batch)
    alt DuplicateKeyException
        Mongo-->>EH: duplicate key error
        EH->>Mongo: fetch existing IDs
        EH->>Mongo: insert only new documents
    else Batch failure
        EH->>EH: retry each message individually
        EH->>DLT: route unrecoverable messages
    end
```

### Account History Persistence

A separate `Consumer` function binds to the `account-event` topic under its own consumer group (`events-batch-group-${CLUSTER_COLOR}`), independent of the general account consumer. `AccountEventsService` processes these batches and selects only the following event types for storage:

- `ACCOUNT_CREATED`
- `ACCOUNT_MERGED`
- `ACCOUNT_TERMINATED`
- `FRAUD_ADDED` / `FRAUD_DELETED`
- `IDENTIFIER_ADD` / `IDENTIFIER_MERGE` / `IDENTIFIER_REMOVE` / `IDENTIFIER_UPDATE`
- `MEMBERSHIP_REMOVED`
- `ACCOUNT_STATUS_LEVEL_CHANGED`

These events are written to the `accountUserEvents` collection in the `events` MongoDB database. Errors are caught per-event and logged rather than retried or dead-lettered.

### Post-Processors

Post-processors are triggered after successful persistence of a batch. Each one reacts to a specific event type and produces a side-effect onto Kafka.

#### Account Snapshot Trigger

`SnapshotPostProcessor` fires after any `AccountEventType` is persisted, with the exception of `ACCOUNT_SNAPSHOT_REQUESTED`, `ACCOUNT_STATUS_LEVEL_CHANGE_REQUESTED`, and `UNKNOWN`. It emits an `ACCOUNT_SNAPSHOT_REQUESTED` event onto `account-snapshot-event` for each distinct `accountId` in the batch, using the most recent event per account to avoid redundant triggers. Programs listed in the `core.app.program-disabled-snapshots` configuration property are silently skipped.

```mermaid
sequenceDiagram
    participant EH as EventHandler
    participant PP as SnapshotPostProcessor
    participant Kafka as account-snapshot-event

    EH->>PP: batch persisted (AccountEventType)
    PP->>PP: deduplicate by accountId
    PP->>PP: check program denylist
    PP->>Kafka: emit ACCOUNT_SNAPSHOT_REQUESTED per accountId
```

#### Point Reservation Unlock

`BookingPostProcessor` fires on `AccountEventType.BOOKING_ADDED`. For each booking in the batch it constructs a `PointReservation` unlock command using the `redemptionId`, `referenceId`, or `bookingId` as the operation ID, in that priority order. Unlock commands are published in batches of up to 20 as `PointReservationEvent` onto `account-points-reservation-event`. Events belonging to program `"hug"` are explicitly skipped.

#### Status Level Recalculation Trigger

`StatusLevelPostProcessor` fires on `ACCOUNT_CREATED` (only when the `requestLevelChange` flag is set on the event) and on `LEVEL_BOOKING_ADDED`. It emits an `ACCOUNT_STATUS_LEVEL_CHANGE_REQUESTED` event back onto the `account-event` topic to initiate recalculation in the downstream account service.

#### User Deletion Anonymisation

`UserPostprocessor` fires on `UserEventType.USER_DELETED`. It issues a reactive MongoDB `updateMulti` on the `userEvents` collection in the user events database, setting `anonymized=true` and removing the `subject` field from all prior events belonging to the deleted `userId`, excluding the deletion event itself.

```mermaid
sequenceDiagram
    participant EH as EventHandler
    participant PP as UserPostprocessor
    participant Mongo as user events DB

    EH->>PP: USER_DELETED persisted
    PP->>Mongo: updateMulti where userId matches\nset anonymized=true, unset subject\nexclude deletion event
```

## MongoDB Database Topology

The service maintains simultaneous connections to 13 MongoDB databases. Each `ReactiveMongoTemplate` is resolved at runtime by `ReactiveMongoTemplateResolver` based on the event domain.

| Database | Domain events stored |
|---|---|
| `events` | Account history (`accountUserEvents` collection) |
| `account` | Account events (general consumer group) |
| `enduser` / `user` | User events |
| `membership` | Membership events |
| `transaction` | Transaction events |
| `coupon` | Coupon events |
| `notifications` | Push notification events |
| `statuspointcalculation` | Status point calculation events |
| `ratingengine` | Rating engine events |
| `program` | Program events |
| `productcatalog` | Product catalog events |
| `accountidentifier` | Account identifier events |
| `user-app` | User app events |

Templates are lazily created and cached as Spring singletons on first use. A `@Retryable` annotation handles race conditions during initialisation.

## Participating Services and Repositories

**Kafka topics consumed (~25):**

- `account-event` (two consumer groups: general persistence + account history)
- `transaction-event`
- `user-event`
- `coupon-event`
- `membership-event`
- `workflow-event`
- `push-notification-event`
- approximately 18 additional domain topics

Consumer group pattern: `kafkabatchhandler-group-${CLUSTER_COLOR}`. The account-history binding uses `events-batch-group-${CLUSTER_COLOR}`.

**Kafka topics produced:**

- `account-snapshot-event` — snapshot triggers from `SnapshotPostProcessor`
- `account-points-reservation-event` — point reservation unlocks from `BookingPostProcessor`
- `account-event` — status-level recalculation triggers from `StatusLevelPostProcessor`
- `kafka-batch-failed-event` — dead-letter queue for unrecoverable messages

**MongoDB:** 13 databases as detailed in the topology table above.

**Elastic APM:** All consumers are instrumented. `ElasticApm.currentTransaction().captureException()` is called inside the per-message retry loop so individual message failures are visible in APM traces.

## Sync vs Async Behavior

Synchronous behavior:

- `ReactiveMongoTemplate` resolution and lazy initialisation on first event for a domain
- `PersistEventFilter` evaluation before any insert
- deduplication logic on `DuplicateKeyException`
- per-message retry loop before dead-lettering

Asynchronous or event-driven behavior:

- all inbound consumption is Kafka batch-driven; the service has no HTTP surface
- post-processors publish outbound Kafka messages reactively after bulk insert completes
- `ApplicationStartedEventListener` defers consumer startup until the full Spring context is ready, creating an intentional async gap between process start and Kafka polling

The main operational caveat is the deferred consumer startup. The service is alive and healthy before it begins consuming. Kafka lag metrics will show growth in this window; this is expected behavior, not a stall.

## Failure Modes and Gotchas

- **Deferred consumer startup causes misleading lag.** All consumers are started with `auto-startup: false` and only enabled inside `ApplicationStartedEventListener` once the full context is ready. Kafka consumer lag will appear to grow from the moment the pod starts until consumers register. This is intentional and not an incident signal on its own.

- **MongoDB misconfiguration fails silently at startup.** The service connects to 13 MongoDB databases, but each `ReactiveMongoTemplate` is created lazily on first use rather than eagerly at boot. A missing or wrong DB URI will throw a `RuntimeException` only when the first event for that domain arrives. Startup health checks will pass even with broken DB config.

- **Single shared dead-letter topic for all domains.** All unrecoverable messages across all 25+ topics route to a single `kafka-batch-failed-event` topic, keyed by the original partition number. There is no per-domain DLT. Consumers of this topic must inspect the message payload to determine which domain the failure came from. The retry back-off is exponential with a `maxElapsedTime` of 3 seconds, so the service retries very aggressively before giving up.

- **`PersistEventFilter` silently drops certain account events.** `ACCOUNT_SNAPSHOT_REQUESTED`, `ACCOUNT_STATUS_LEVEL_CHANGE_REQUESTED`, and `ACCOUNT_CREATED` are consumed from the account topic but are not written to the account MongoDB database. They are used only to trigger downstream post-processor actions. Developers querying the account event store for these types will find nothing.

- **Hard-coded program skip in `BookingPostProcessor`.** Point reservation unlocks are unconditionally skipped for program `"hug"` via a hard-coded string comparison. There is no configuration property and no code comment explaining the reason. This rule is invisible to operators who are not reading the source.

- **Blue/green deployment via `CLUSTER_COLOR`.** Consumer group names include `${CLUSTER_COLOR}`. Blue and green deployments maintain independent consumer group offsets. If `CLUSTER_COLOR` is missing or blank at startup, the consumer group name becomes `kafkabatchhandler-group-` and both deployments will share offsets, causing duplicate processing.

- **High `max.poll.records` creates memory pressure during spikes.** The consumer is configured with `max.poll.records=10000` in batch mode, meaning a single poll can load 10,000 messages into memory simultaneously. CPU is provisioned at 3,000m (3 cores) with autoscaling, but memory-heavy event payloads during traffic spikes can cause GC pressure or OOM before the autoscaler reacts.

- **Dockerfile base image mismatch.** The `Dockerfile` references `openjdk:8-jre-slim` but `build.gradle` targets Java 21. The built image will only work correctly if the CI pipeline overrides the base image or injects a Java 21 runtime. This should be verified and corrected before any changes to the build pipeline.

## Related Specs and Adjacent Domains

- [Account Service](/internal/account-service)
- [Transaction Service](/internal/transaction-service)
- [User Service](/internal/user-service)
- [Coupon Service](/internal/coupon-service)
- [Workflow Service](/internal/workflow-service)
- [Push Notification Service](/internal/push-notification-service)
- [Search Service](/internal/search-service)
- [Reporting Service](/internal/reporting-service)
- [Rule Engine](/internal/rule-engine)
