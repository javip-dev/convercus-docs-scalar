# User Service

The User service is a `domain service` for program-scoped end-user profiles. It owns the durable user record, registration data, user-domain custom-property values, and the user lifecycle events that downstream systems consume. The public contract looks like one API, but the full internal picture includes gateway version routing, `event-service` for legacy user timelines, `membership-core` for registration completion and cleanup decisions, and `auth-admin-core` for login-side credential projection. For the contract surface, see the [User API reference](/user).

## Service or Surface Summary

The user domain is centered on one business object: the end-user profile within a single program. Its primary responsibilities are:

- create, read, replace, patch, and anonymize users
- create and delete registration data attached to a user
- emit password-reset and notification-request events
- manage per-user custom-property values
- keep program-level custom-property definitions synchronized locally

This is not a federated API surface in the same way as account. Most write ownership stays inside `user-core-v2`, but several adjacent services materially affect the lifecycle that operators and maintainers observe.

Two route families matter internally:

- legacy `/users/...` gateway routes mainly hit `user-core-v2` `v1` and `v2` handlers
- newer `/v2/users/...` public routes map create, replace, and patch into `user-core-v2` `v3` handlers, while registration-data reads still map to older controller paths

The published spec also includes `GET /events/users/{userId}`, but that read is not served by `user-core-v2`. Gateway routes it to `event-service`'s legacy user-events endpoint.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> Gateway[gateway]
    Gateway --> UserCore[user-core-v2]
    Gateway --> EventService[event-service legacy user timeline]

    UserCore --> Mongo[(MongoDB users + registration data)]
    UserCore --> UserTopic[[Kafka user-event]]
    MembershipTopic[[Kafka membership-event]] --> UserCore
    ProgramTopic[[Kafka program]] --> UserCore

    UserCore --> MembershipCore[membership-core status lookup]
    UserTopic --> AuthAdmin[auth-admin-core]
    MembershipTopic --> AuthAdmin
```

The architecture shape is:

- `user-core-v2` is the write owner for user profile and registration-data state
- `gateway` owns the externally visible route shape and backend version mapping
- `membership-core` advances registration completion asynchronously and is consulted during cleanup
- `auth-admin-core` turns user credential and lifecycle events into login-ready auth records
- `event-service` exposes the legacy user-event history read path

## What This Domain Owns

`user-core-v2` owns:

- the MongoDB user document keyed by `userId` and scoped by `program`
- uniqueness of `emailAddress` within a program
- registration-data persistence for pending and completed registrations
- user anonymization behavior on delete
- validation and storage of user-domain custom-property values
- publication of user lifecycle events on the `user-event` topic

Contract-visible user fields include profile data such as name, email, address, gender, birth date, phone, and custom properties. Registration data is a separate persisted object, not just another attribute on the user document.

Credentials are only partially user-owned. `user-core-v2` hashes the submitted password and emits `CREDENTIALS_CREATED` or `CREDENTIALS_CHANGED`, but `auth-admin-core` is the system that stores login-ready credentials and serves the login flow.

## Ownership and Boundaries

The operational split is:

- `user-core-v2`: source of truth for profile, registration-data state, anonymization, and user lifecycle events
- `auth-admin-core`: source of truth for end-user authentication records and login sessions
- `membership-core`: source of truth for memberships; user service reacts to membership creation and queries membership status during pending-registration cleanup
- `event-service`: source of truth for the legacy user-event timeline returned by `GET /events/users/{userId}`
- `gateway`: route policy and backend version selection layer

That split matters because several endpoints that look like simple CRUD are actually coordination points:

- password update does not persist login credentials locally in `user-core-v2`; it emits a credential-change event for auth consumers
- password-reset and resend-notification requests only emit events when the referenced user exists and otherwise complete quietly
- delete is anonymization-first and depends on downstream consumers to converge their own projections

## Contract-Visible Behavior vs Implementation-Backed Behavior

Contract-visible behavior from the spec:

- CRUD on users
- password-reset and notification-request endpoints
- registration-data reads and deletes
- custom-property writes
- a user-event history endpoint

Implementation-backed behavior from repo evidence:

- gateway decides which backend controller version receives a given public path
- registration completion is driven by `MEMBERSHIP_CREATED`, not by a direct user write
- auth readiness depends on downstream credential projection in `auth-admin-core`
- legacy user-event reads come from `event-service`, not from the user service itself
- pending-registration cleanup depends on both age and external membership state

## Core Entities and Read Models

### User

The main user document is program-scoped and indexed by program plus email uniqueness. It is the durable read model returned by direct user reads and the subject of `USER_CREATED`, `USER_CHANGED`, and `USER_DELETED`.

### User Registration Data

Registration data stores the extra key-value payload attached to a user during registration. It tracks `createdAt` and `completedAt`.

This object is operationally important because:

- resend-notification only works for users with pending registration data
- membership-created events mark the registration as completed
- stale pending-registration cleanup uses registration state plus membership status to decide whether to delete registration data only or anonymize the whole user

### Credential Projection

The user domain emits hashed-password credential events, but it does not own the final login projection. `auth-admin-core` consumes those events and creates or updates the end-user auth record.

### User Event Timeline

The timeline exposed by `GET /events/users/{userId}` is a historical read from `event-service` legacy endpoints. Internally, treat it as an adjacent read model rather than a native `user-core-v2` capability.

## Main Flows

### User creation

User creation is synchronous until the initial user document insert, then event-driven for downstream consistency.

The flow is:

1. Build a new program-scoped user with generated `userId`
2. Validate custom properties and email uniqueness
3. Insert the user into MongoDB
4. Optionally persist registration data
5. Emit `USER_CREATED`
6. Optionally emit `REGISTRATIONDATA_CREATED`
7. Optionally emit `CREDENTIALS_CREATED`

If event publication fails during creation, the service attempts to roll the inserted user back. That makes create more defensive than a pure fire-and-forget write, but downstream convergence still depends on Kafka consumers.

### Replace and patch

Replace and patch both load the current user, enforce email uniqueness when email changes, validate custom-property rules, and emit `USER_CHANGED`. Internally, the write path is event-first from a system perspective: the service constructs the next user state and publishes the change event that downstream consumers react to.

Profile PATCH preserves `customProperties` only when the patch map omits that field. When `customProperties` is present, the submitted list is assigned as the full next list; omitted existing entries are not merged back into the user.

### Password update and password reset

There are two separate concepts:

- `PATCH /users/{userId}/password` emits `CREDENTIALS_CHANGED` for an existing user
- `POST /users/password-reset-request` emits `NEW_PASSWORD_REQUESTED` for an existing user resolved by login plus program

The reset-request path is intentionally quiet for unknown users. It logs the miss and returns without exposing a not-found response.

### Notification resend

`POST /users/resend-notification-request` only emits a notification event for users that both exist and still have pending registration data. Missing users and already-completed registrations both collapse into log-only no-op behavior.

### Registration completion and cleanup

Registration completion is asynchronous. `user-core-v2` listens to `MEMBERSHIP_CREATED` and updates the matching registration record by setting `completedAt`.

Pending-registration cleanup is separate maintenance behavior:

- records older than the configured window are eligible
- completed registrations only lose the registration-data record
- incomplete registrations are checked against `membership-core`
- if membership exists, registration data is deleted
- if membership does not exist, the user is anonymized through the normal delete path

This is one of the most important domain flows to understand operationally because it couples user cleanup to both time and external membership state.

### Custom-property writes

Per-user custom-property writes are validated against program-defined custom-property definitions synchronized into the service from the `program` topic.

The service enforces:

- the custom property must exist for the program
- the submitted value must match the configured type
- list-valued properties must use one of the configured allowed values
- mandatory custom properties cannot be removed

Custom-property add, update, and delete operations ultimately emit `USER_CHANGED` with a modified user payload.

Dedicated user custom-property routes mutate one property while preserving the rest of the user's custom-property list.

## Participating Services and Repositories

### `user-core-v2`

Primary owner of the domain. Hosts versioned controllers, persists users and registration data in MongoDB, validates custom properties, and publishes user events.

### `gateway`

Owns the public route contract seen by clients and operators. For this domain it is especially important because:

- `/users/...` and `/v2/users/...` do not map one-to-one to backend controller package names
- `GET /events/users/{userId}` is wired to `/event-service/legacy/events/users/{userId}`
- route versioning in the public contract can hide backend handler-version changes

### `membership-core`

Participates in two ways:

- emits `MEMBERSHIP_CREATED`, which marks registration data complete
- answers membership-status checks used by stale pending-registration cleanup

It does not own user records, but it materially affects whether registration is considered complete and whether cleanup deletes registration data or anonymizes the user.

### `auth-admin-core`

Consumes `CREDENTIALS_CREATED`, `CREDENTIALS_CHANGED`, `USER_CHANGED`, and `USER_DELETED` to provision or update end-user authentication records. It also resolves membership context over HTTP when provisioning missing end users, which means auth readiness can lag behind user writes and can degrade into a locked auth record if membership data is unavailable.

### `event-service`

Serves the legacy user-event timeline through a read-only controller under `/legacy/events/users/:userId`. In this context it is an adjacent read model, not a write participant.

## Sync vs Async Behavior

Synchronous behavior:

- get user and list users
- get registration data
- initial user document insert during create
- validation of email uniqueness and custom-property rules before write events
- lookup of custom-property definitions from the service's local projection

Asynchronous or eventually consistent behavior:

- credential availability in `auth-admin-core` after credential events
- registration completion after `MEMBERSHIP_CREATED`
- downstream consumers reacting to `USER_CREATED`, `USER_CHANGED`, and `USER_DELETED`
- historical event visibility through `event-service`
- pending-registration cleanup outcomes when membership status is resolved through another service

The practical consequence is that a successful user write does not guarantee every downstream read model has converged immediately. This matters most for login readiness, registration completion, and cross-service user projections.

## Failure Modes and Gotchas

- Delete is anonymization-first, not a hard delete. The profile is scrubbed, zip code is reduced to the first two characters when present, birth date is reduced to year granularity, and configured custom properties such as `BrevoID` may be retained for specific programs.
- Password-reset and resend-notification requests intentionally do not reveal whether the user exists. Missing users result in log-only behavior and an empty successful completion path.
- User creation depends on event publication after the initial insert. The service attempts rollback on failure, but downstream consumers are still required for full system convergence.
- Pending-registration cleanup is time-based and external-state-dependent. The default threshold is 24 hours, and the final action depends on `membership-core` status.
- Custom-property writes depend on the service's local projection of program-defined property metadata. If program-topic synchronization is stale or missing, otherwise valid writes can fail.
- The service exposes maintenance and management endpoints beyond the user OpenAPI contract, including pending-registration cleanup routes and broad management endpoint exposure.
- The custom-property listing controller still looks internally inconsistent: it maps `GET /users/customproperties` while declaring a required `programId` path variable. Keep this endpoint marked as suspect until separately verified.
- Public version names hide backend version differences. For example, public `/v2/users` create, replace, and patch routes are backed by newer `user-core-v2` handlers while other user routes remain on older controller families.

## Related Specs and Adjacent Domains

- [User API reference](/user): contract truth for the public surface
- [Account Service](/internal/account-service): adjacent guide for a federated API surface that composes account data across multiple domain owners
- [Rule Engine](/usage/rule-engine): adjacent domain for business-rule evaluation, not a direct owner of user behavior

Adjacent repos that frequently matter when debugging this domain are:

- `gateway`
- `membership-core`
- `auth-admin-core`
- `event-service`
