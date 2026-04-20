# Push Notification Service

The Push Notification service lets you inspect notifications, delivery targets, hourly operations, and device tokens for a program. It also exposes the command path for registering and deleting push tokens, but the actual token state is synchronized asynchronously by background consumers. For the full contract surface, see the [Push Notification API reference](/push-notification).

## What This Capability Does

Use this service when you need to:

- list notifications and inspect a single notification
- inspect the targets generated for a notification
- look up token counts for one or more resource IDs
- register, update, retrieve, list, or delete a push token
- review hourly notification send and open aggregates
- check service or platform health

## Key Concepts

### Program context

Most endpoints expect a `program` request header. Without it, the service rejects the request or treats it as invalid for non-health routes.

### Push tokens

Push-token create, update, and delete requests are event-driven. The HTTP response confirms the request was accepted, then background consumers persist the token and synchronize its Firebase topics.

### Notifications and targets

Notifications are read models. A notification can be listed directly, inspected by ID, or expanded into its generated targets. The target records show who was reached, who failed, and why.

### Operations

Operations are hourly aggregates. They summarize sent and opened notifications for a program over a date range.

## Common Workflows

### Register a token

Call `PUT /pushtoken/{deviceToken}` with the device metadata and the current program context. Use `GET /pushtoken/{deviceToken}` to confirm the token later, or `GET /pushtoken?target=...&targetValue=...` to inspect a token set by scope.

### Inspect a notification

Use `GET /notification` to find the notification, then `GET /notification/{notificationId}` for the read model and `GET /notification/{notificationId}/targets` for the per-recipient delivery records.

### Review delivery activity

Use `GET /operations` when you need the hourly send/open rollup for a program. For read-only resource metrics, use `GET /notification/devices` or `GET /notification/devices/{resourceId}`.

## Client-Relevant Caveats and Constraints

- `POST /pushtoken/{deviceToken}` is deprecated. Use `PUT` for new integrations.
- Token writes are not immediate persistence writes. Treat them as asynchronous commands.
- Delivery can lag when the downstream target projection is still catching up.
- `monitoring/health` is for platform checks, not client business logic.
- `GET /notification/devices` expects resource IDs and returns counts once the read model has converged.

## Related Reference and Next Steps

- [Push Notification API reference](/push-notification) for routes, schemas, and status values
- [Internal Push Notification Service](/internal/push-notification-service) for the architecture-backed view of the platform
