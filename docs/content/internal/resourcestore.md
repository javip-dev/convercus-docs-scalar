# Resource Store

resourcestore-core is the `central binary asset storage service` for Convercus loyalty programs. It acts as a thin, opinionated storage proxy: callers send base64-encoded files (images, PDFs, ZIPs, CSVs) over HTTP, and the service takes full ownership of decoding, MIME-sniffing, persisting to Scaleway S3, and recording metadata in MongoDB. Callers get back a stable resource ID they can use for later retrieval or deletion. The service has no business logic of its own beyond routing to the right bucket — it exists so that every other Convercus service has a single, reliable place to park binary assets without managing S3 credentials or key conventions themselves.

## Service or Surface Summary

resourcestore-core exists to:

- accept base64-encoded binary payloads from authenticated internal services and store them on Scaleway S3
- return a stable resource ID that callers can reference without knowing S3 internals
- serve stored binaries back on demand, either as raw bytes or re-encoded as base64
- delete individual resources on demand, removing both the S3 object and the MongoDB metadata record
- maintain a separate public upload path for coupon-related images that land in a publicly accessible S3 bucket
- automatically purge all assets belonging to a program when a `PROGRAM_DELETED` event arrives on Kafka

The active HTTP surface is the `v2` controller set. The `v1` controller contains a single deprecated PATCH endpoint that remains for compatibility only.

## Architecture Overview

```mermaid
flowchart LR
    InternalSvc[Internal Convercus services] -->|POST / GET / DELETE| API[resourcestore-core API]
    CouponSvc[Coupon / coupon-related callers] -->|POST public image| API

    API --> PrivateSvc[ResourceStoreService]
    API --> PublicSvc[PublicResourcesService]

    PrivateSvc -->|upload / download / delete| S3Private[(S3: convercus-resource-store\nprivate bucket)]
    PrivateSvc --> Mongo[(MongoDB\nResource metadata)]

    PublicSvc -->|upload with public-read ACL| S3Public[(S3: coupon-resources\npublic bucket)]
    PublicSvc --> Mongo

    Kafka[(Kafka\nprogram topic)] -->|PROGRAM_DELETED| Cleanup[ProgramDeletedHandler]
    Cleanup --> S3Private
    Cleanup --> S3Public
    Cleanup --> Mongo
```

The architecture shape is:

- `ResourceStoreService` owns the full lifecycle (store, get, delete) for program-scoped private resources against the `convercus-resource-store` bucket.
- `PublicResourcesService` owns the upload path for coupon images that must be publicly reachable, writing to the `coupon-resources` bucket with a public-read ACL.
- `ProgramDeletedHandler` (Kafka consumer) fans out to two `BucketCleaner` implementations to drain both buckets and then calls MongoDB to remove all metadata for the deleted program.
- MongoDB holds the metadata index — the actual bytes live only in S3.

## What This Domain Owns

This domain owns:

- the binary objects stored in both S3 buckets, keyed by its own structured naming convention
- the Resource metadata documents in MongoDB (id, program, path, MIME type, property, domain, timestamps)
- the public URL namespace `https://coupons.resources.convercus.io/` for coupon images
- S3 key structure conventions across environments

This domain does not own the content or business meaning of the files it stores. It does not validate whether an image is suitable for a campaign, whether a PDF matches an invoice schema, or whether a ZIP has the right internal structure. It is a storage proxy, not a content management system. The services that upload assets remain responsible for the validity and lifecycle of the content they send.

## Main Flows

### Store a Resource (Private)

An authenticated internal service posts a `ResourceDataV2` payload (base64-encoded binary with type hints) to the program-scoped endpoint. The service validates that the program header and path parameter agree, decodes the binary, MIME-sniffs the content type, constructs the S3 key, and uploads the object to the private bucket. It then writes the metadata document to MongoDB and returns `201 Created` with a `Location` header and a `resource-id` response header.

```mermaid
sequenceDiagram
    participant Caller as Internal service
    participant API as resourcestore-core
    participant S3 as S3: convercus-resource-store
    participant Mongo as MongoDB

    Caller->>API: POST /v2/program/{programId}/resources (base64 payload)
    API->>API: validate program/programId consistency
    API->>API: base64 decode + MIME-sniff
    API->>S3: upload object at env/domain/property/program/year/month/day/id.ext
    S3-->>API: upload confirmed
    API->>Mongo: save Resource metadata document
    Mongo-->>API: saved
    API-->>Caller: 201 Created, Location + resource-id headers
```

### Retrieve a Resource

The caller provides the program and resource ID. The service looks up the metadata in MongoDB to resolve the S3 key, then streams the object from S3. By default the response is `application/octet-stream`. If the caller sends `Accept: text/plain`, the bytes are re-encoded to base64 before returning. S3 reads are retried up to two times on `SdkClientException` with a 100 ms fixed delay.

```mermaid
sequenceDiagram
    participant Caller as Internal service
    participant API as resourcestore-core
    participant Mongo as MongoDB
    participant S3 as S3: convercus-resource-store

    Caller->>API: GET /v2/program/{programId}/resources/{resourceId}
    API->>Mongo: look up resource metadata
    Mongo-->>API: resource document (S3 path, type)
    API->>S3: stream object bytes (retried up to 2x on SdkClientException)
    S3-->>API: binary content
    API-->>Caller: bytes (octet-stream) or base64 (text/plain)
```

### Delete a Resource

The caller provides the program and resource ID. The service confirms ownership, deletes the object from S3, and removes the metadata document from MongoDB. Returns `204 No Content` on success.

### Store a Public Coupon Image

This is a separate path used specifically by coupon-related callers that need an asset to be reachable via a public URL without authentication. The service accepts a base64 `ResourceData` payload (optionally with a caller-supplied ID), decodes it, MIME-sniffs the type, writes a temporary file to the local JVM working directory, and uploads the object to the `coupon-resources` bucket with a public-read ACL. The persistent URL stored in MongoDB always starts with `https://coupons.resources.convercus.io/`. The entry points are `/v2/public/resources`, `/v2/coupons/images`, and `/v2/public/images` — all route to the same handler.

```mermaid
sequenceDiagram
    participant Caller as Coupon service or similar
    participant API as resourcestore-core
    participant Disk as Local temp file
    participant S3 as S3: coupon-resources (public)
    participant Mongo as MongoDB

    Caller->>API: POST /v2/public/resources (base64 payload, optional id)
    API->>API: base64 decode + MIME-sniff
    API->>Disk: write temporary file
    API->>S3: upload with public-read ACL
    S3-->>API: upload confirmed
    API->>Disk: delete temp file
    API->>Mongo: save Resource metadata with public URL
    API-->>Caller: 201 Created, resource-id header
```

### Program Deletion Cleanup

The service consumes the `program` Kafka topic (binding: `program-in-0`). On receiving a `PROGRAM_DELETED` domain event, it fans out to two `BucketCleaner` implementations in parallel:

- `ResourceStoreBucketCleaner` removes all objects from `convercus-resource-store` whose key prefix matches the deleted program's environment/domain/property/program path.
- `ImageRepositoryBucketCleaner` removes coupon and system-download objects from `coupon-resources` for the same program.

After both cleaners complete, `deleteAllByProgram` is called on the MongoDB repository to remove all metadata documents for that program.

```mermaid
sequenceDiagram
    participant Kafka as Kafka: program topic
    participant Handler as ProgramDeletedHandler
    participant Cleaner1 as ResourceStoreBucketCleaner
    participant Cleaner2 as ImageRepositoryBucketCleaner
    participant S3Priv as S3: convercus-resource-store
    participant S3Pub as S3: coupon-resources
    participant Mongo as MongoDB

    Kafka->>Handler: PROGRAM_DELETED event
    Handler->>Cleaner1: clean env/domain/property/program prefix
    Cleaner1->>S3Priv: delete matching objects
    Handler->>Cleaner2: clean coupon + system-download objects
    Cleaner2->>S3Pub: delete matching objects
    Handler->>Mongo: deleteAllByProgram
```

## S3 Bucket Structure

Two buckets are in use, both on Scaleway S3 (`https://s3.fr-par.scw.cloud`, region `fr-par`):

**`convercus-resource-store`** — private bucket for program-scoped authenticated resources.

Key convention:

```
{environment}/{domain}/{property}/{programId}/{year}/{MONTH}/{day}/{resourceId}.{ext}
```

Example: `production/transaction/receiptimage/program123/2026/APRIL/13/abc123.jpg`

The `environment` segment is the active Spring profile (`development`, `staging`, `production`). This means resources uploaded in different environments land in separate key prefixes within the same bucket. Access is private; callers always retrieve via the service API, never directly from S3.

**`coupon-resources`** — public bucket for coupon images and system-level download assets.

Objects are uploaded with a public-read ACL. The canonical public URL prefix is `https://coupons.resources.convercus.io/`. This URL is what gets stored in MongoDB and returned to callers; the underlying S3 key structure mirrors the same environment prefix convention.

## Participating Services and Repositories

Typical callers of resourcestore-core are any internal service that needs to store a user-facing or program-facing binary asset, including:

- [Coupon Service](/internal/coupon-service) — primary consumer of the public coupon image path
- [Transaction Service](/internal/transaction-service) — receipt images and transaction-related attachments
- [Reporting Service](/internal/reporting-service) — report exports (PDFs, CSVs, ZIPs)
- [Workflow Service](/internal/workflow-service) — workflow-driven file output actions

Infrastructure dependencies:

- **Scaleway S3** — primary binary storage for both private and public buckets; accessed via the AWS SDK pointed at the Scaleway-compatible endpoint.
- **MongoDB** — stores `Resource` metadata documents; two indexes are defined on the `Resource` collection: `program` and `property`. The reactive Spring Data MongoDB driver is used throughout.
- **Kafka** — consumes the `program` topic to receive `PROGRAM_DELETED` lifecycle events and trigger the full asset cleanup flow.
- **con-common-tools** — internal shared library (`com.convercus.io:con-common-tools:0.0.3`) from Convercus Artifactory; utilities used are not externally documented.

## Sync vs Async Behavior

Synchronous behavior:

- all HTTP endpoints: store, get, delete for private resources
- all HTTP endpoints: store for public coupon images
- program/programId header validation on every authenticated request
- MIME-sniffing and base64 decoding at request time
- S3 upload and MongoDB write within the same reactive pipeline before the HTTP response is sent

Asynchronous or event-driven behavior:

- `PROGRAM_DELETED` cleanup is driven entirely by Kafka; there is no HTTP endpoint to trigger it manually
- S3 read retries (up to 2 attempts, 100 ms delay) occur transparently within the reactive stream before the response is delivered

There is no background job, scheduled task, or cache layer in this service. Every HTTP response waits for both the S3 operation and the MongoDB write to complete before returning.

## Failure Modes and Gotchas

- **Kafka consumer is disabled by default.** The `program-in-0` consumer has `auto-startup: false` in `application.yml`. Program deletion cleanup will not run unless the consumer is started. Verify whether startup is managed by an `ApplicationStartedEventListener` or an external operator toggle before deploying to a new environment. Missing this means deleted programs accumulate orphaned assets indefinitely.

- **The v1 PATCH endpoint is deprecated and should not be used in new integrations.** The update flow at `PATCH /v1/program/{programId}/resources/{resourceId}` uses a MongoDB-backed optimistic lock with a 20-attempt backoff retry at 200 ms intervals. It is explicitly marked `//todo remove deprecated` in the source. Use the store-then-delete pattern via v2 endpoints instead.

- **S3 retry coverage is narrow.** Read retries only catch `SdkClientException`. Any transient network error that the AWS SDK does not wrap in that exception type will not be retried and will surface as an immediate failure to the caller.

- **Orphaned temp files on upload failure.** The public coupon upload path writes a temporary file to the local JVM working directory before pushing to S3. The temp file is deleted after a successful upload, but a failure during the S3 call will leave it on the pod's filesystem. Monitor pod disk usage if upload error rates are elevated.

- **15 MB codec limit.** The WebFlux codec `max-in-memory-size` is set to 15 MB. Because base64 inflates binary size by roughly 33 %, the effective maximum uploadable binary is around 11 MB. Payloads above the codec limit will fail at the framework layer with no retries.

- **Environment prefix isolation.** The active Spring profile becomes the first segment of every S3 key. Resources stored in `development` and `staging` share the same bucket as `production` but under separate prefixes. Cleanup operations use this prefix to scope deletions, so an incorrect `SPRING_PROFILES_ACTIVE` value could cause production keys to be skipped during cleanup or, in the worst case, incorrectly targeted.

- **Artifactory uses plain HTTP.** The internal Convercus Artifactory dependency host uses `http://` (not `https://`) and requires `allowInsecureProtocol = true` in `build.gradle`. This is a build-time concern but must be accounted for in CI/CD pipeline security scanning or proxy configurations.

## Related Specs and Adjacent Domains

- [Coupon Service](/internal/coupon-service)
- [Transaction Service](/internal/transaction-service)
- [Reporting Service](/internal/reporting-service)
- [Workflow Service](/internal/workflow-service)
- [Program Service](/internal/program-service)
- [Search Service](/internal/search-service)
- [Account Service](/internal/account-service)
