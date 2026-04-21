# Search Service

The Search service is a shared platform capability for program-scoped search across coupon, account, user, store, partner, and interaction-point indexes. It is a projection-driven read service: upstream Kafka events keep Elasticsearch current, and the `/v2/search` API fans out across those indexes with a multi-search request. For the contract surface, see the [Search API reference](/search).

## Service or Surface Summary

Search service exists to give one entry point for searching the Convercus read model. It does not own the source data for the underlying entities; it owns the query path, the projection path, and the response shaping that makes the read model usable.

The surface provides:

- a single program-scoped search endpoint
- optional narrowing to one domain type
- relevance-ranked grouped results
- preview or extended result payloads
- asynchronous projection maintenance for the searchable indexes

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> API[Search API]
    API --> SearchService[search-core SearchService]
    SearchService --> ES[Elasticsearch msearch]
    SearchService --> ResultBuilder[ResultBuilder]
    ResultBuilder --> Response[SearchResult]

    Kafka[Kafka topics: account-event, coupon-event, membership-event, program, user-event, index-restore-event] --> Consumers[search-core consumers]
    Consumers --> Projections[Domain event handlers]
    Projections --> ES
    Projections --> Restore[Index restore replay]
    Restore --> ES
```

The important split is:

- `search-core` owns the search orchestration and the read-model maintenance code
- Elasticsearch stores the queryable projections
- upstream domain services own the canonical data that eventually becomes searchable
- Kafka carries the domain changes that keep the indexes in sync

## What This Domain Owns

Search service owns:

- fan-out search execution across the supported domain indexes
- result grouping by domain type
- preview generation and extended source hydration
- index projection updates from upstream events
- cleanup of program-scoped projections when a program is deleted

It does not own the canonical records for the underlying domains. Those records live upstream and are mirrored into search-specific indexes.

## Ownership and Boundaries

The operational split is:

- `search-core`: source of truth for the search read model and query behavior
- Elasticsearch: source of truth for the searchable projections
- Kafka event streams: source of truth for change notifications that drive projection updates
- upstream domain producers: source of truth for account, coupon, membership, program, and user changes

That split matters because a successful write in an upstream system does not mean the search index is already current. Search is read-optimized and eventually consistent by design.

## Core Entities and Read Models

### DomainType

The service supports six searchable domains:

- `COUPON`
- `USER`
- `STORE`
- `INTERACTIONPOINT`
- `PARTNER`
- `ACCOUNT`

Each domain maps to its own Elasticsearch index family and has its own query builder.

### SearchQuery

The request body contains a trimmed `searchTerm` and an optional `type`.

- omit `type` to search every supported domain
- provide `type` to search only one domain

### SearchResult

The response is grouped by domain type. It includes the trimmed search term, the total number of hits across the searched domains, and the grouped result lists.

### SingleSearchResult

Each result includes:

- `preview`
- `refId`
- `type`
- optional `source` when extended mode is requested

For interaction-point results, `refId` is derived from `interactionId`; for the other domains, it comes from the document id.

## Query Semantics

Search execution is synchronous at the API boundary, but it is built on projection data that is maintained asynchronously.

Behavior to keep in mind:

- when `type` is omitted, the service issues one multi-search request per supported domain
- when `type` is present, only that domain is queried
- each request targets the `<domain>-<active profile>` index family
- results are sorted by score descending
- `limit` defaults to 10 and is bounded to 100
- `extended=true` returns the full indexed source after light normalization
- `partnerId` in the request context narrows the query to matching partner-scoped documents when present

Supported search fields are domain-specific:

- coupon: id, title fields, description, name, external code, external reference, and custom properties
- account: account id, identifiers, owner email and name fields, owner address fields, and birth date
- user: account id, user id, partner id, email, birth date, name fields, and custom properties
- store: id, partner id, name, address fields, external reference code, and custom properties
- partner: id, name, and custom properties
- interaction point: id, partner id, business unit id, business unit type, interaction id, name, type, and custom properties

## Main Flows

### Search request path

```mermaid
sequenceDiagram
    participant Client
    participant API as Search API
    participant Service as SearchService
    participant ES as Elasticsearch
    participant Builder as ResultBuilder

    Client->>API: POST /v2/search
    API->>Service: RequestContext + SearchQuery
    Service->>ES: msearch over one or more domain indexes
    ES-->>Service: domain hits
    Service->>Builder: build grouped response
    Builder-->>Client: SearchResult
```

The controller passes a `RequestContext` into the service, the service fans out across the matching domains, and the result builder converts raw hits into grouped search results.

### Projection maintenance path

Search projections are fed by the Kafka consumers declared in `ConsumerTopics`:

- account events
- coupon events
- membership events
- program events
- user events
- index-restore events

The restore listener replays payloads into the matching domain handlers, and the program event service performs asynchronous delete-by-query cleanup across every search index family when a program is deleted.

## Participating Services and Repositories

### `search-core`

Owns the search API controller, query builders, result shaping, and projection handlers.

### Elasticsearch

Stores the per-domain indexes that are queried and maintained by the service.

### Kafka event streams

Provide the upstream events that keep the indexes current and allow restore/replay behavior.

## Sync vs Async Behavior

Synchronous behavior:

- search requests
- query limit validation
- result grouping and source hydration

Asynchronous or eventually consistent behavior:

- projection updates from upstream events
- replay of restore events into the matching handlers
- program-wide delete-by-query cleanup

The practical consequence is that read-after-write assumptions are safe only for the search API itself, not for the freshness of the underlying indexed data.

## Failure Modes and Gotchas

- `limit` outside the 1-100 range fails validation.
- Missing or lagging projections can return stale results even when the upstream source already changed.
- The default response is preview-oriented. Use `extended=true` only when the consumer needs the full source payload.
- Search is program-scoped. A document from another program should not appear unless the context is wrong or the index is stale.
- Program deletion cleanup is asynchronous and can lag behind the delete event.

## Related Specs and Adjacent Domains

- [Search API reference](/search): contract truth for the search surface
- [Account Service](/usage/account-service): adjacent domain for account-scoped search targets
- [Coupon Service](/usage/coupon-service): adjacent domain for coupon search targets
- [User Service](/usage/user-service): adjacent domain for user search targets
