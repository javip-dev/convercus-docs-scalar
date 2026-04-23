# Webhook Service

The Webhook Service sends Convercus domain events to external systems. Programs define subscriptions, Convercus creates delivery actions when matching events occur, and clients can inspect delivery history or retry failed deliveries. For the contract surface, see the [Webhook API reference](/webhooks).

## What This Capability Does

Use the Webhook Service to:

- create and maintain event subscriptions for a program
- discover supported event types and domain types
- inspect delivery attempts and delivery history
- pause, resume, empty, or retry subscription queues
- retry one failed delivery action
- review dated delivery operation aggregates
- create the predefined Convercus Analytics webhook bundle

## When To Use This Surface

Use this surface when an external system needs to react to Convercus events without polling. Typical consumers include analytics pipelines, integration middleware, customer-data platforms, support tooling, and back-office systems that need event-driven updates.

Do not use this surface to create new event types. Clients can subscribe to supported events, but they cannot extend the event catalog through the public API.

## Main Objects This Surface Works With

- Webhook subscription: maps one supported event to a target URL and queue behavior.
- Action: one delivery attempt created from a matching event.
- Delivery history: state and outcome records for delivery attempts.
- Event catalog: supported events and domain types available for subscription.
- Operations: dated aggregate counts for delivery activity.

## High-Value Workflows

### Create or change a subscription

Use `POST /webhooks/action-config` to create a subscription. Use `PATCH /webhooks/action-config/{id}` for partial changes and `PUT /webhooks/action-config/{id}` when replacing the subscription configuration.

The subscription defines the event, target URL, and queue behavior. The API validates that the event exists in the catalog and that the target URL is unique within the program.

### Inspect the event catalog

Use `GET /webhooks/event` to list supported events and `GET /webhooks/domain-type` to list the supported domain groupings. Use these reads before building configuration screens or validating client-side subscription choices.

### Inspect delivery activity

Use `GET /webhooks/action` for delivery attempts, `GET /webhooks/history` for delivery history, and `GET /webhooks/operations` for dated aggregate counts. Use these together when troubleshooting whether an event matched a subscription, whether delivery was attempted, and what the latest outcome was.

### Retry failed delivery

Use `POST /webhooks/action/retry/{actionId}` to retry one failed action. Use `POST /webhooks/action-config/{id}/retry` to retry failed actions for one subscription.

Retries re-enter the delivery pipeline; they do not replay the outgoing HTTP request inline during the API call.

### Bootstrap Convercus Analytics

Use `POST /webhooks/integration/convercus-analytics` when setting up the predefined webhook bundle for Convercus Analytics. Treat this as setup automation rather than routine subscription management.

## Client-Relevant Caveats

- Subscription changes are asynchronous. Reads can briefly lag after create, update, or delete operations.
- The event catalog is static from the client perspective. Clients cannot add new supported events through the public API.
- Delivery retries are delayed by the worker pipeline, so a failure is not immediately retried in place.
- The operations endpoint is an aggregate report, not a raw history feed.
- The analytics delete route uses the published path spelling `DELETE /webhooks/integration/concercus-analytics/{alias}`. Call the contract path exactly as documented.

## Related Guides and References

- [Webhook API reference](/webhooks) for endpoint and schema details
- [Workflow Service](/guides/usage/capabilities/workflow-service) when the event response should trigger Convercus-side automation
