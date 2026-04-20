# Program Service

The Program service is a `domain service` for program records, program configuration, partner and store hierarchy, interaction points, product catalog structures, tags, status levels, rating settings, resources, and program-scoped operational data across Convercus programs. The public API looks like one admin surface, but the implementation is event-first: writes publish domain events, local handlers persist the resulting state, and a few read paths use short-lived cache windows. For the contract surface, see the [Program API reference](/programs).

## Service or Surface Summary

The service owns the program control plane:

- create, retrieve, and change program-scoped data models
- manage program config, feature flags, app config, and dynamic properties
- manage partners, stores, interaction points, tags, custom properties, endpoints, groups, subgroups, items, rating data, blacklists, and resources
- expose operational records and status-level configuration
- coordinate logo and image uploads through the shared resource store

The important internal distinction is that `program-core` owns the program domain, but it is not a pure local CRUD service. Most write paths create a domain object, publish an event, and rely on local event handlers to persist the resulting state.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> API[Program API controllers]
    API --> ProgramSvc[Program domain services]
    ProgramSvc --> Kafka[[Kafka program / ratingconfig / statuslevelconfig topics]]
    Kafka --> Handlers[Local event handlers]
    Handlers --> Mongo[(MongoDB collections)]

    ProgramSvc --> ResourceStore[resourcestore-core]
    ProgramSvc --> Cache[Short-lived caches]
    ProgramSvc --> Mongo
```

The architecture shape is:

- controllers validate request shape and headers, then delegate to domain services
- domain services publish events for most write operations
- local event handlers consume those events and persist the actual MongoDB state
- partner and store flows reuse the same program context and cache layers
- resource uploads are delegated to `resourcestore-core`

## What This Domain Owns

`program-core` owns:

- program records and coalition-program settings
- program configuration, including app-specific config and dynamic properties
- partner, store, interaction point, tag, custom-property, endpoint, group, subgroup, and item state
- rating config, rating levels, and status level sets
- blacklists and operational records
- the read models used by the published program APIs

This domain does not own the actual binary/resource storage for uploaded logos or images. That responsibility stays with `resourcestore-core`, while `program-core` owns the references and the program-facing resource metadata.

## Ownership and Boundaries

The operational split is:

- `program-core`: source of truth for program-owned domain objects and the published program API
- `resourcestore-core`: source of truth for uploaded public resources and logo assets
- MongoDB: persistence layer for program, config, partner, store, catalog, tag, interaction-point, status-level, rating-config, and related records
- Kafka: transport for program, rating config, and status-level events

That split matters because many endpoints are coordination points:

- program creation publishes an event and then creates default interaction points asynchronously
- program deletion publishes a delete event and the cleanup service later scans MongoDB collections
- config updates persist and broadcast a new config snapshot
- partner and store writes validate program context and may call the resource store before persistence

## Core Entities or Read Models

### Program

The program is the top-level loyalty container. It anchors the rest of the configuration surface and carries coalition-program settings, identifiers, and lifecycle state.

### ProgramConfig

Program config is the app-facing configuration model. It includes self-service, user app, POS app, identifier, feature, module, and dynamic-property data.

### Partner and Store

Partners and stores form the operational hierarchy under a program. They also act as the parent context for interaction points, catalog data, and resource-backed assets.

### InteractionPoint

Interaction points are the program-facing binding between a business unit and the program context. The detailed representation resolves the referenced partner and store chain.

### Catalog and Reference Data

Groups, subgroups, items, tags, custom properties, endpoints, rating levels, rating config, status level sets, and blacklists are all part of the same program domain, even when their routes are split across versions.

## Main Flows

### Program lifecycle and domain events

Most write paths follow the same pattern:

1. validate the request and program context
2. build the domain object
3. publish an event on the program stream
4. let the local handler persist the resulting MongoDB document

```mermaid
sequenceDiagram
    participant Client
    participant API as Program API
    participant Service as Program service
    participant Kafka as Kafka topics
    participant Handler as Local event handler
    participant Mongo as MongoDB

    Client->>API: create or update program-scoped data
    API->>Service: validate and build domain object
    Service->>Kafka: publish domain event
    Kafka->>Handler: deliver event
    Handler->>Mongo: persist resulting state
    Mongo-->>Handler: saved document
```

### Program configuration
Program config is split into a general config endpoint and app-specific subresources. Reads are cached briefly by the controller, which means a caller can observe a stale response for a short window after an update.

### Partner, store, and resource flows
Partner and store creation flows validate the program context before writing. When a request includes a base64 logo payload, the service uploads the asset to `resourcestore-core` first and then stores the returned path or identifier in the partner record.

Store creation and updates also validate custom properties against the program-local custom-property definitions before the event is published.

### Catalog, ratings, and status levels
Groups, subgroups, items, tags, endpoints, rating config, rating levels, and status level sets all follow the same program-scoped ownership model. The implementation keeps these families separate because their update rules differ, but they all belong to the same program surface.

### Deletion and cleanup
Program deletion is asynchronous. The delete API publishes a program delete event, and a background cleanup service later scans MongoDB databases and collections to remove matching documents. Internally, the cleanup service caches status so repeated checks do not rescan the entire data set on every request.

## Participating Services and Repositories
### `program-core`
Primary owner of the program domain. Hosts the controllers, domain services, Mongo repositories, event publishers, and local event handlers.

### `resourcestore-core`
Stores uploaded resource and logo assets that program partner flows reference.

### Kafka topics
`program`, `ratingconfig-event`, and `statuslevelconfig-event` move program-owned changes between the write path and the persistence handlers.

### MongoDB
Persists the program, config, partner, store, catalog, tag, custom-property, endpoint, interaction-point, status-level, rating-config, blacklist, and operational documents.

## Sync vs Async Behavior
Synchronous behavior:

- request validation
- program config reads and writes at the API boundary
- partner/store/catalog/tag/resource command acceptance
- rating and status-level command submission

Asynchronous or eventually consistent behavior:

- program creation default interaction-point generation
- program deletion cleanup
- event-handler persistence of most write paths
- short public cache windows on program config reads

The practical consequence is that a successful mutation response does not always mean every downstream read path has converged yet.

## Failure Modes and Gotchas
- Program config reads are cached for a short window, so read-after-write verification can briefly lag behind the last mutation.
- Program deletion is not immediate. Cleanup status can be cached as `REQUESTED` while the background job is still running.
- Base64 logo uploads are delegated to `resourcestore-core`; invalid or oversized payloads fail before the partner record is persisted.
- Coalition-program changes are gated by program and rating configuration rules, so a request can fail even when the payload shape is valid.
- Custom-property validation is enforced at the domain layer for partner and store writes, so apparently valid requests can still fail if the program-local definitions do not match.

## Related Specs and Adjacent Domains
- [Program API reference](/programs)
