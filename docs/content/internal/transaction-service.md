# Transaction Service

The Transaction service is a `domain service` for retail transaction creation, preview, lookup, and filtered reads across Convercus programs. The public contract in this repository is intentionally narrow, but the implementation also includes validation and account-linked transaction handling. For the contract surface, see the [Transaction API reference](/transaction).

## Service Summary

Use the Transaction service when you need to:

- create or preview retail transactions
- list transactions by external reference
- retrieve a transaction by id with partner and store enrichment
- validate an interaction-point context before committing a transaction
- execute account-linked earn or pay-with-points flows
- publish transaction events that downstream consumers materialize

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or gateway] --> API[Transaction API controllers]
    API --> Retail[TransactionService]
    API --> AccountTx[AccountTransactionService]
    API --> Validate[TransactionValidationService]

    Retail --> Program[ProgramService]
    Retail --> RatingConfig[RatingConfigService]
    Retail --> Rating[RatingEngineClient]
    Retail --> ResourceStore[ResourceStoreService]

    AccountTx --> Account[AccountService]
    AccountTx --> Coupon[AccountCouponService]
    AccountTx --> Pwp[PayWithPointHandler]
    AccountTx --> Rating
    AccountTx --> RatingConfig

    Retail --> Events[TransactionStreams]
    AccountTx --> Events
    Events --> TxListener[TransactionEventListener]
    Events --> AccountTxListener[AccountTransactionEventListener]
    TxListener --> TxRepo[(TransactionRepository)]
    AccountTxListener --> TxRepo
```

The architecture shape is publish-then-materialize:

- the API layer assembles and validates the transaction request
- rating, coupon, account, and program-context checks happen before publication
- the service publishes a transaction event
- local event listeners materialize the transaction into MongoDB
- read paths hydrate partner and store references from cached program projections

## What This Domain Owns

This domain owns:

- retail transaction requests and their preview path
- account-linked earn and pay-with-points execution
- transaction persistence through event consumption
- filtered list and get-by-id lookups
- partner and store enrichment for returned transactions
- receipt-image upload orchestration for executed writes

It does not own:

- account balance or status truth, which belongs to `account-core`
- rating logic, which belongs to `ratingengine`
- coupon rules or account-coupon eligibility truth, which originates from coupon events and `ruleengine`
- program master data, which is projected from `program-core`
- receipt storage, which is delegated to `resourcestore-core`

## Ownership and Boundaries

`TransactionService` owns the retail transaction write path. It chooses a transaction id, validates program context, rates the transaction, optionally uploads a receipt image, and publishes the transaction event.

`AccountTransactionService` owns the account-linked branch. It handles earn transactions, pay-with-points transactions, balance reservation, and account transaction publication.

`ProgramService` owns the local program projection used by transaction reads and context resolution. It caches partners, stores, interaction points, and program records so transaction flows can enrich responses without calling the program service on every request.

`TransactionValidationService` reuses the same creation pipeline but stops at interaction-point context resolution. That makes it a useful internal guardrail, even though it is not part of the narrow public contract in this spec.

## Core Entities and Read Models

### Transaction

The transaction is the durable business record used by the read API and downstream consumers. It carries the program, account, partner, store, amount, value timing, and transaction type.

### ProgramContext

Program context is the resolved interaction-point view used to determine where the transaction happened. It contains the program, interaction point, and optional partner/store data.

### RatingConfig

The rating config decides how the transaction is rated and whether pay-with-points is allowed for the current program context.

### AccountCoupon and RatingCoupon

Account coupons are projected from coupon events and filtered against rule-engine conditions before they are converted into rating coupons for transaction enrichment.

### SearchSettings

Search settings drive the account transaction list path. The search path is a Mongo aggregation with program, account, date, type, partner, and external-id filters.

## Main Flows

### Retail create and preview

Retail writes follow the same validation path until the final publish step.

```mermaid
sequenceDiagram
    participant Client
    participant API as Transaction API
    participant Program as ProgramService
    participant Rating as RatingEngine
    participant ResourceStore as ResourceStore
    participant Events as TransactionStreams
    participant Listener as TransactionEventListener
    participant Repo as TransactionRepository

    Client->>API: POST /transactions or /transactions/preview
    API->>Program: resolve program context
    Program-->>API: program / partner / store / interaction point
    API->>Rating: rate transaction and apply business checks
    alt execute
        API->>ResourceStore: upload receipt image when present
        API->>Events: publish transaction event
        Events->>Listener: consume event
        Listener->>Repo: persist transaction
    else preview
        API-->>Client: rated transaction only
    end
```

Important behavior:

- the API assigns a transaction id when `customTransactionId` is absent
- preview uses the same core validation path but does not publish an event
- executed flows can upload a receipt image before publication
- the read model may lag behind the write response because persistence is event-driven

### Account-linked earn and pay-with-points

The account-linked branch adds account validation and point reservation:

- earn flows validate the account, enrich coupons, rate the transaction, and publish an account transaction event
- pay-with-points flows validate the account, resolve the rating config, reserve points, and then publish the account transaction event
- pay-with-points requests can fail fast if another transaction is already in progress for the account

This branch is important internally because it explains why transaction behavior depends on `account-core`, `coupon-core`, `ruleengine`, and `ratingengine` even though those details are not exposed in the narrow retail-only public reference.

### List and retrieve

The read paths are backed by Mongo and then enriched:

- `GET /transactions/{transactionId}` loads the transaction and hydrates partner/store references when ids are present
- `GET /transactions` filters by `externalId` and uses the current program projection to hydrate the same references

If partner or store projections are missing, the transaction is still returned; enrichment is best-effort rather than a hard failure.

## Participating Services and Repositories

- `account-core` for account validation and point reservation
- `ratingengine` for point calculation
- `ruleengine` for coupon eligibility evaluation that feeds transaction enrichment
- `coupon-core` through coupon and account-coupon events projected locally
- `program-core` for program, partner, store, and interaction-point projections
- `resourcestore-core` for receipt-image storage
- local Mongo repositories for transactions, coupons, programs, partners, stores, interaction points, and rating configs

## Sync vs Async Behavior

Synchronous:

- request validation
- program-context resolution
- rating and coupon enrichment
- receipt-image upload before publication on execute flows

Asynchronous or event-driven:

- transaction persistence after publication
- account transaction persistence after account transaction publication
- coupon and program projection updates that transaction reads depend on

The practical consequence is that a successful create response does not guarantee that every downstream read model has converged yet.

## Failure Modes and Gotchas

- `customTransactionId` is protected by a distributed lock, so duplicate custom ids fail fast.
- Receipt images are decoded from Base64 and must stay at or below 10 MB.
- The pay-with-points path rejects zero-amount requests and enforces account balance constraints.
- `account-core` must report the account as active for the relevant transaction type.
- Transaction lookup and list enrichment depend on cached program projections; stale projections can temporarily affect partner/store hydration.
- The transaction bootstrap path uses lazy initialization and only marks readiness after the delayed binding start completes in non-test profiles.

## Related Specs and Adjacent Domains

- [Transaction API reference](/transaction)
- [Account Service](/internal/account-service) for the adjacent account surface that consumes transaction outcomes
- [Coupon Service](/internal/coupon-service) for coupon and account-coupon behavior that transaction enrichment depends on
- [Rule Engine](/usage/rule-engine) for the condition model used during coupon evaluation
