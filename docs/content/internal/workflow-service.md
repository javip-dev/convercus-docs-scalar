# Workflow Service

The Workflow service is a `supporting engine` for node-based automation across Convercus programs. It lets operators define workflows as directed graphs of actions, trigger them from Kafka events, cron schedules, or webhook calls, and then inspect runs, nodes, filters, variables, and logs. For the contract surface, see the [Workflow API reference](/workflows).

## Service or Surface Summary

The workflow engine exists to:

- define and update workflow graphs
- manage program-scoped and workflow-scoped variables
- inspect run history, node logs, and operation aggregates
- rerun failed executions or specific runs
- provide seeded action and event catalogs for workflow authors
- bridge workflow execution to downstream Convercus services and infrastructure

The active HTTP surface is the `v2` controller set. The older program-path routes remain in the document as legacy compatibility paths and are explicitly deprecated in the implementation.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or gateway] --> API[Workflow controllers]
    API --> WorkflowSvc[WorkflowService]
    API --> RunSvc[WorkflowRunService]
    API --> ActionSvc[ActionService]
    API --> VariableSvc[VariableService]
    API --> EventSvc[EventService]

    WorkflowSvc --> Mongo[(MongoDB)]
    WorkflowSvc --> Kafka[(Kafka action events)]
    RunSvc --> Mongo
    RunSvc --> Cache[(Redis cache)]
    RunSvc --> Bull1[(scheduledWorkflows queue)]
    RunSvc --> Bull2[(rerunWorkflows queue)]
    Kafka --> RunSvc
    EventSvc --> ConvercusAPI[Convercus API /webhooks/event]

    ActionSvc --> Account[account-core]
    ActionSvc --> Coupon[coupon-core]
    ActionSvc --> Transaction[transaction-core]
    ActionSvc --> User[user-core]
    ActionSvc --> Program[program-core]
    ActionSvc --> Search[search-core]
    ActionSvc --> Push[push-notification service]
    ActionSvc --> Wallet[wallet-service]
    ActionSvc --> Postgres[data warehouse / Postgres]
    ActionSvc --> Sftp[SFTP endpoints]
```

The architecture shape is:

- `WorkflowService` owns workflow persistence, graph edits, operation aggregation, and cache invalidation for event-triggered workflows.
- `WorkflowRunService` owns execution, scheduling, reruns, auto-retries, and run/log materialization.
- `ActionService` is the dispatcher that translates seeded action definitions into calls to adjacent services.
- `VariableService` owns variable persistence and type coercion.
- `KafkaService` publishes workflow mutation events and consumes configured domain topics to trigger runs.
- `EventService` builds the event catalog from the upstream webhook event list filtered by the configured consume topics.

## What This Domain Owns

This domain owns:

- workflow definitions, including trigger type, trigger value, active state, restricted state, and optional JSON responses
- workflow nodes and their parent-child execution tree
- workflow filters and the condition matrices attached to nodes
- program-scoped and workflow-scoped variables
- run records, run logs, operation aggregates, and sample payloads
- time-triggered scheduling and event-triggered execution for active workflows

This domain does not own the business truth of the downstream data it manipulates. The workflow engine orchestrates actions against adjacent services, but account, coupon, transaction, search, user, and program ownership still lives elsewhere.

## Ownership and Boundaries

`WorkflowService` owns the durable workflow graph:

- create, update, delete, and list workflows
- create, update, and delete nodes and filters
- export and import workflow payloads
- generate sample payloads for event-triggered workflows
- invalidate cached event-triggered workflow lookups when trigger settings change

`WorkflowRunService` owns execution mechanics:

- persist a run before execution starts
- execute root nodes in parallel and recurse through node trees
- calculate the final run status
- persist logs and operations after the run completes
- schedule cron workflows through BullMQ
- queue automatic retries and reruns

`ActionService` owns the action catalog and dispatch switch. The workflow engine does not hard-code every downstream behavior in the controller layer; it routes through seeded actions that fan out into adjacent services such as account, coupon, transaction, search, wallet, push notifications, Postgres, and SFTP.

`VariableService` owns workflow and program variable persistence. Values are stored according to the declared type and are also used by workflow actions through the variable replacement layer.

`EventService` is the catalog adapter. It calls the upstream webhook event endpoint, filters the result down to configured consume topics, and injects `USER_LOGGED_IN` because that event is not exposed by the upstream list.

## Core Entities or Read Models

### Workflow

A workflow is the automation definition. The important fields are:

- `triggerType` with values `EVENT`, `TIME`, or `WEBHOOK`
- `triggerValue`, which stores the event list, cron expression, or webhook trigger metadata
- `active`, which controls whether the workflow is runnable or schedulable
- `restricted`, which marks the workflow as restricted in the API
- `jsonResponse`, which can turn a workflow run into a custom HTTP response
- `autoRetries`, which controls automatic retry attempts

### Node

A node is one action step in the workflow graph. Nodes can point to a parent node, which makes the graph a tree rather than a flat list. Each node points at a seeded action definition and carries action parameters.

### Filter

A filter is attached to a node and blocks execution when its condition matrix does not pass. The API enforces one filter per node. The `conditions` field is a matrix, so the evaluation model is AND within each condition group, not a free-form OR tree.

### Variable

Variables are stored as program-scoped or workflow-scoped records. The declared type controls how the value is parsed and reused during execution.

### Run

A run records one workflow execution and captures status, payload, timestamps, and retry metadata. Runs are persisted before execution starts and then updated as the workflow finishes.

## Main Flows

### Create and update workflow definitions

Workflow creation and update are where trigger semantics matter most.

- webhook-triggered workflows get a generated `/v2/workflows/{workflowId}/run` URL
- active time-triggered workflows are scheduled through BullMQ
- imported workflows are created inactive and must be enabled later
- changing a workflow to webhook mode refreshes the trigger URL
- changing trigger settings can invalidate the cached event-triggered lookup list

### Run a workflow

```mermaid
sequenceDiagram
    participant Client
    participant API as Workflow controller
    participant WorkflowSvc as WorkflowService
    participant RunSvc as WorkflowRunService
    participant ActionSvc as ActionService
    participant Downstream as Adjacent services
    participant Mongo as MongoDB

    Client->>API: POST /v2/workflows/{workflowId}/run
    API->>WorkflowSvc: load workflow and validate context
    API->>RunSvc: runWorkflow(runId, workflowId, program, payload)
    RunSvc->>Mongo: store run
    RunSvc->>ActionSvc: execute root nodes
    ActionSvc->>Downstream: dispatch seeded actions
    RunSvc->>Mongo: update run, logs, operations
    API-->>Client: custom JSON response or run envelope
```

Important behavior:

- the run request executes the workflow before returning
- `jsonResponse` can turn the endpoint into a custom response writer
- `force_return_run=true` bypasses the custom response path
- `force_run=true` can bypass the active-state check

### Triggered execution

Event-triggered workflows are driven by Kafka. The service subscribes to the topics listed in `CONSUME_TOPICS`, caches matching workflows per program and event type for 5 minutes, and runs every active match. If the cache is stale, activation and deactivation can lag briefly.

Time-triggered workflows are driven by BullMQ job schedulers. The scheduler is updated when the workflow is created, updated, activated, disabled, or deleted. The queue name is `scheduledWorkflows`.

### Reruns and retries

Rerun behavior is split between user-initiated reruns and automatic retries:

- `POST /runs/{runId}/rerun` marks the source run retried and starts a new run with the original payload
- `POST /runs/rerun-all` queues reruns for failed runs and long-running pending runs
- `autoRetries` uses fixed delays of 5 seconds, 30 seconds, and 5 minutes
- failed workflows can also send monitoring alerts when retry budget is exhausted

### Variables and filters

Variables are available in two scopes:

- program-scoped variables
- workflow-scoped variables

The workflow-scoped route is preferred for workflow-specific state. The legacy program-path routes remain visible for compatibility only.

Filters are a single-node gate. A node can have only one filter, and its condition groups must all pass before the node executes. When a filter fails, the run is marked `FILTERED` rather than treated as an infrastructure error.

## Participating Services and Repositories

The workflow engine integrates with:

- `account-core`
- `coupon-core`
- `transaction-core`
- `user-core`
- `program-core`
- `search-core`
- `push-notification-service`
- `wallet-service`
- `data warehouse` / PostgreSQL
- SFTP endpoints
- Kafka, Redis, MongoDB, and BullMQ for orchestration and persistence

The most important repo-local pieces are:

- `workflow.service.ts` for workflow lifecycle and cache invalidation
- `workflow-run.service.ts` for execution and scheduling
- `action.service.ts` for action dispatch
- `variable.service.ts` for variable storage and coercion
- `kafka.service.ts` for event consumption and action event publication

## Sync vs Async Behavior

Synchronous behavior:

- workflow CRUD and graph edits
- node and filter validation
- run initiation and action dispatch inside the current execution
- variable reads and writes at the API boundary

Asynchronous or event-driven behavior:

- Kafka-triggered workflow execution
- BullMQ-scheduled time workflows
- auto-retry queueing
- rerun-all job queueing
- action event publication for downstream consumers
- cache invalidation and cache-backed event-trigger lookups

The main read-after-write caveat is the 5-minute event-trigger cache. A workflow that changes trigger state may not be reflected immediately in the event lookup path.

## Failure Modes and Gotchas

- An empty `CONSUME_TOPICS` value disables event-triggered workflows without failing startup.
- `KAFKA_OFF=true` disables Kafka entirely.
- `CUSTOM_CODE` executes JavaScript through `eval`, so workflow edit access is effectively code execution access.
- `action/actions` and the `workflows/:program` and `variables` route families are legacy compatibility paths.
- `jsonResponse` is only valid for webhook-triggered workflows.
- The API rejects a workflow update that sets `jsonResponse` on a non-webhook trigger.
- The scheduler and retry queues are separate; a rerun is not the same thing as an auto-retry.
- A node can only have one filter.

## Related Specs and Adjacent Domains

- [Workflow API reference](/workflows)
- [Account Service](/internal/account-service)
- [Coupon Service](/internal/coupon-service)
- [Transaction Service](/internal/transaction-service)
- [Search Service](/internal/search-service)
- [Push Notification Service](/internal/push-notification-service)
- [Rule Engine](/usage/rule-engine)
