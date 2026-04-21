# Webhook Service

The Webhook Service lets programs subscribe to domain events, review delivery results, and bootstrap the Convercus Analytics integration. It sits on top of an asynchronous delivery pipeline, so writes are accepted first and the worker services converge the stored state afterward. For the contract surface, see the [Webhook API reference](/webhooks).

## What This Capability Does

- create and maintain webhook subscriptions for a program
- list the event catalog and the available domain types
- inspect delivery actions, delivery history, and aggregated operations
- retry failed deliveries, either one at a time or in batches
- generate the webhook bundle needed to wire Convercus Analytics

## Key Concepts

`Webhook subscription` is the rule that maps a program event to a target URL. `Action` is one delivery attempt created from a matching event. `Delivery history` records the outcome and state changes for each action. `Event catalog` is the set of supported domain events, and `Operations` are the daily aggregated counts used for reporting.

`All routes are program-scoped.` Clients must send the current program context, and subscription changes only become visible everywhere after the delivery pipeline finishes reconciling the new state.

## Common Workflows

### Create Or Change A Subscription

Use the subscription endpoints to define the target URL, event, and optional queue behavior. The API validates that the event exists in the catalog and that the target URL is unique within the program. Because the underlying persistence is event-driven, a successful write does not mean every read path has converged yet.

### Retry A Failed Delivery

Use the action retry endpoint when one delivery has failed and should be retried immediately. Use the subscription retry endpoint when you want to retry all failed actions for a subscription. Both flows re-enter the asynchronous delivery pipeline rather than replaying the HTTP request inline.

### Bootstrap Convercus Analytics

The analytics integration endpoint creates a generated bundle of webhook subscriptions for Convercus Analytics. Treat it as setup rather than routine subscription management, because it creates many ActionConfig records at once and stores the integration API key on each generated subscription.

## Client-Relevant Caveats And Constraints

- Subscription changes are asynchronous. Reads can briefly lag after create, update, or delete operations.
- The event catalog is static and seeded from service data at startup. Clients cannot add new supported events through the public API.
- Delivery retries are delayed by the worker pipeline, so a failure is not immediately retried in place.
- The operations endpoint is a dated aggregate report, not a raw history feed.
- The analytics delete route uses the contract path spelling `concercus`, so clients must call the published path exactly.

## Related Reference And Next Steps

- [Webhook API reference](/webhooks) for endpoint and schema details
