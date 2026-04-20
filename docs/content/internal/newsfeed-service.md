# Newsfeed Service

The Newsfeed service is a `domain service` for editorial posts, campaign assignments, target audiences, booking-driven feed messages, and account-facing newsfeed composition in the Convercus user app. The public API looks like a single feed surface, but the implementation is split across posts, target audiences, Kafka consumers, BullMQ scheduling, Redis caches, and a few Convercus API lookups. For the contract surface, see the [Newsfeed API reference](/newsfeed).

## Service Summary

The service owns the content layer that users and program managers see as "newsfeed":

- editorial post creation, update, publication, cloning, scheduling, and deletion
- campaign assignment for account-scoped visibility
- target audience definition and validation
- booking-driven newsfeed messages created from Kafka or direct API writes
- read-time composition of posts and booking messages into one feed response
- cache invalidation for post, assignment, and feed reads

## Architecture Overview

```mermaid
flowchart LR
    Manager[Program manager / operator] --> API[Newsfeed API]
    EndUser[End user] --> API

    API --> Posts[PostsService]
    API --> Audience[TargetAudienceService]
    API --> Message[NewsfeedMessageService]

    Posts --> Mongo[(MongoDB)]
    Posts --> Redis[(Redis + in-memory cache)]
    Posts --> Queue[BullMQ posts queue]
    Posts --> Kafka[[Kafka: userapp-event / notify-event]]
    Posts --> Program[Program API]
    Posts --> Coupon[Coupon API]
    Posts --> Push[Push-notification events]

    Audience --> Coupon
    Audience --> Program
    Audience --> Kafka

    Kafka --> Message
    Kafka --> Cleaner[CleanerService]
    Kafka --> AccountCoupon[Account-coupon minimal projection]
```

The important architectural split is:

- `PostsService` owns post lifecycle, publication, scheduling, and feed composition
- `TargetAudienceService` validates campaign reach using coupon and program data
- `NewsfeedMessageService` owns booking-backed feed entries
- `KafkaService` synchronizes booking, coupon, and program events into local projections and cleanup
- `PushNotificationsService` and `PushNotificationsV2Service` emit notification events when posts or assignments request them

## What This Domain Owns

`user-app-newsfeed` owns:

- the post document and its lifecycle state
- the post-assignment document used for campaign visibility
- the target-audience document used to define campaigns
- the newsfeed-message document used for booking-driven feed content
- the account-coupon-minimal projection used while composing feed items
- Redis and in-memory caches for post reads, feed reads, and pagination

The domain does not own program configuration, coupon truth, or push delivery itself. It calls those services when it needs their data, then stores only the local projection needed to answer the feed request efficiently.

## Ownership and Boundaries

The operational boundary is broader than the API surface:

- `PostsController` and `PostsV2Controller` expose the editorial post APIs
- `PostsAssignController` and `PostsAssignV2Controller` manage campaign assignment
- `NewsfeedController`, `NewsFeedV2Controller`, and `NewsFeedV3Controller` resolve feed reads
- `TargetAudienceController` and `TargetAudienceService` own campaign audience definition
- `NewsfeedMessageController` and `NewsfeedMessageService` create booking-backed feed entries
- `KafkaService` listens for `account-event`, `coupon-event`, and `program` changes
- `CleanerService` handles program deletion cleanup across collections and stored images

That split matters because some user-visible feed behavior comes from local writes, while other behavior comes from asynchronous projection updates or later cache invalidation.

## Core Entities

### Post

The post is the editorial record. It carries localized content, optional coupon links, target audience data, visibility windows, and campaign metadata.

### NewsAssign

The assignment record makes a campaign post visible to a specific account and can carry payload data used when content variables are rendered.

### TargetAudience

The target audience is the reusable campaign definition. It is validated against coupon and partner data before a campaign post can use it.

### NewsFeedMessage

The newsfeed message is the booking-side feed entry. It is created from Kafka booking events or through the explicit v1 message endpoint.

## Main Flows

### Editorial post lifecycle

```mermaid
sequenceDiagram
    participant Manager
    participant API as Newsfeed API
    participant Posts as PostsService
    participant Queue as BullMQ
    participant Push as Push notifications
    participant Kafka as Kafka

    Manager->>API: create or update post
    API->>Posts: validate languages, audience, and image
    Posts->>Queue: schedule publish or delete job when needed
    Posts->>Kafka: emit NEWS_CREATED / NEWS_UPDATED / NEWS_DELETED
    alt pushNotification enabled
        Posts->>Push: emit notification event
    end
```

Post publication is synchronous at the API boundary, but it can queue follow-up work:

- scheduled publish and delete jobs are handled by BullMQ
- published posts can emit push-notification events
- campaign posts can be expanded into account assignments after publication

### Campaign assignment and audience validation

Campaign posts rely on audience validation before they can be used:

- `TargetAudienceService.validateOne()` checks coupon IDs through the coupon service
- partner IDs are validated through the program service
- campaign posts can then be assigned to individual accounts or batches
- assignment writes may also emit push-notification events and Kafka events

Campaign posts are a separate branch of behavior. They are not treated as ordinary editorial posts, and some operations intentionally reject them or behave differently.

### Feed composition

The read path mixes multiple local and remote inputs:

- published posts are read from MongoDB and filtered by language, partner, visibility, and custom properties
- booking messages are read from MongoDB and grouped or filtered when requested
- account-coupon data is resolved from the local minimal projection or the account service
- program config determines which languages are valid and whether content variables can be expanded
- Redis and in-memory caches avoid repeating the same expensive query composition

## Sync vs Async Behavior

Synchronous behavior:

- create and update post requests
- target audience creation, validation, update, and delete
- direct feed reads
- explicit booking-message creation

Async or eventually consistent behavior:

- scheduled post publication and deletion through BullMQ
- Kafka-driven booking ingestion
- program-deletion cleanup
- feed cache invalidation after writes
- push-notification dispatch triggered by post or assignment changes

The main integration rule is that write success does not mean every projection is immediately visible everywhere. Feed reads can briefly reflect cached or downstream state until the cache and projections converge.

## Failure Modes and Gotchas

- `group_by_transaction=true` cannot be combined with `type` on the v2 feed read.
- Audience definitions that contain neither coupon IDs nor partner IDs are not implemented for the account resolution and validation endpoints.
- Campaign posts reject some scheduling paths and variable updates once they already have assignments.
- Newsfeed reads depend on program language availability; if the requested language is not enabled, the service falls back to the program default language.
- The service uses both Redis and an in-memory cache, so stale reads can persist briefly even after a write has completed.
- Program deletion is destructive for this service: related posts, assignments, booking messages, and stored images are removed.

## Related Specs and Adjacent Domains

- [Newsfeed API reference](/newsfeed) for the contract surface
- `program-core` for program config and partner validation
- `coupon-core` for coupon-backed target audience validation and account resolution
- `push-notification-service` for downstream notification delivery behavior
