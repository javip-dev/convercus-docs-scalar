# Workflow Service

The Workflow service is a `supporting engine` for node-based automation across Convercus programs. Use it to create workflows, wire actions into nodes, trigger runs from events, schedules, or webhooks, and inspect the resulting run history and logs. For the contract surface, see the [Workflow API reference](/workflows).

## What This Capability Does

Workflow definitions are directed graphs of actions. Each workflow can be started by one of three trigger types:

- `EVENT` for Kafka-driven automation
- `TIME` for cron-based automation
- `WEBHOOK` for HTTP-triggered automation

The service also manages the supporting pieces around that graph:

- nodes and node parameters
- node filters
- program and workflow variables
- run history, node logs, and operation aggregates
- workflow import/export
- seeded action and event catalogs

The preferred API surface is `v2`. The older program-path routes remain visible as deprecated compatibility paths.

## Key Concepts

### Workflow

A workflow defines the trigger type, trigger value, active state, optional JSON response behavior, and retry settings. Webhook workflows get a generated run URL. Time-triggered workflows use cron scheduling. Event-triggered workflows use the configured consume topics.

### Node

A node is one step in the workflow tree. It points to a seeded action and can have a parent node. That makes the workflow a tree of actions rather than a flat checklist.

### Filter

A filter blocks a node unless its condition groups all pass. The condition model is AND within a group, not OR across the whole filter.

### Variable

Variables can be scoped to a program or to a specific workflow. Their declared type controls how the value is interpreted during execution.

### Run

A run is one execution of one workflow. Runs can be inspected later with the run history, node list, and node log endpoints.

## Common Workflows

### Create a workflow

1. Choose the trigger type and value.
2. Create the workflow definition.
3. Add nodes and optional filters.
4. Activate the workflow when it is ready.

Webhook workflows get a generated `/v2/workflows/{workflowId}/run` URL. Imported workflows are created inactive, so they do not run until you enable them.

### Trigger a workflow run

`POST /v2/workflows/{workflowId}/run` starts a run for the current program. If the workflow defines `jsonResponse`, the endpoint can return the rendered response instead of the standard run envelope unless `force_return_run=true` is set. `force_run=true` can bypass the active-state check when you need to execute an inactive workflow intentionally.

### Inspect execution

Use the run endpoints to inspect the lifecycle:

- list runs for a workflow
- fetch one run by id
- count runs for the workflow
- list the nodes involved in a run
- read the logs for one run node
- view operation aggregates for a date range

### Rerun failures

You can rerun one failed run or queue reruns for all failed and long-running pending runs. Automatic retries exist too, but they are separate from manual reruns.

### Work with variables

Program-scoped variables live under `/v2/variables`. Workflow-scoped variables live under `/v2/workflows/{workflowId}/variables`. Use the workflow-scoped route when the value belongs to a specific workflow definition.

## Client-Relevant Caveats and Constraints

- Prefer the `v2` routes. The legacy program-path routes are retained for compatibility and should not be treated as the preferred integration path.
- Event-triggered workflows only fire for topics listed in `CONSUME_TOPICS`.
- The event-trigger lookup is cached for 5 minutes, so trigger changes can take a short time to show up.
- `CUSTOM_CODE` is a workflow action that executes JavaScript on the server. Treat workflow edit access as privileged access.
- `jsonResponse` only makes sense for webhook-triggered workflows.
- A workflow can be restricted, which changes how it is managed through the API.
- A node can have only one filter.
- The import endpoint creates a workflow in an inactive state.

## Related Reference and Next Steps

- [Workflow API reference](/workflows)
- [Internal Workflow Service Guide](/internal/workflow-service)
