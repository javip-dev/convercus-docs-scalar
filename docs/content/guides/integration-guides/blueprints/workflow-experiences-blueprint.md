# Workflow Experiences Blueprint

Use this blueprint when Convercus workflows coordinate customer-facing actions across channels.

## Flow Overview

```mermaid
flowchart TD
    A[Business trigger] --> B[Workflow definition]
    B --> C[Filter and variable evaluation]
    C --> D[Run execution]
    D --> E[Deliver customer-facing effect]
    E --> F[Inspect run history or retry if needed]
```

## Decision Points

- Separate workflow definition concerns from runtime trigger concerns.
- Use variables and filters intentionally so the workflow matches the right audience and event context.
- Treat experience delivery as the customer-facing outcome of a workflow, not as the workflow itself.

## Business Rules and Failure Modes

- A workflow can be valid structurally but still fail at runtime because of trigger context or downstream delivery issues.
- Inspection and rerun behavior matters for operational support.
- The channel consuming the workflow outcome should be prepared for asynchronous completion rather than immediate deterministic result in every case.

## Related Guides

- [Workflow Service](/guides/usage/capabilities/workflow-service)
- [Webhook Service](/guides/usage/capabilities/webhook-service)
- [Push Notification Service](/guides/usage/capabilities/push-notification-service)
