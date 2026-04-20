# Accounts

An account in Convercus is the durable loyalty container for points, identifiers, memberships, current level context, and account-linked activity. The Account API surface presents that domain as one coherent product surface, but the implementation is federated across several backing services. For the full API surface, see the [Account API reference](/account).

---

## Core Entities

These are the building blocks of the account domain. Understanding what each one represents is the prerequisite for the rest of the account surface.

### Account

The **Account** is the durable loyalty container. It defines the account's lifecycle state and gives the rest of the platform a stable identity to attach balances, identifiers, memberships, transactions, and coupons to.

An account moves through four business states:
- `ACTIVE` — the account can participate normally in loyalty flows
- `LOCKED` — the account still exists, but activity is restricted
- `INACTIVE` — the account is no longer the active target, for example after a merge
- `TERMINATED` — the account is no longer usable

### AccountAggregate

The **AccountAggregate** is the current account read model assembled by `account-core`. It is not a separate business object exposed to clients directly. It is the internal projection that brings together the account's current balance, identifiers, bookings, level bookings, fraud state, custom properties, memberships snapshot, and merge metadata.

When the account surface serves reads, it is typically serving some projection of this aggregate rather than replaying raw history.

### AccountDetails

**AccountDetails** is the enriched read model that client-facing consumers typically want. It combines core account state with related information such as identifiers, current level context, and membership information.

The important distinction is that `AccountDetails` is a composite view, not a separate system of record.

### Identifier

An **Identifier** is a code linked to an account so the account can be found and used through a card number, barcode, alias, or similar external handle.

Two responsibilities are split across services:
- account association, add flows, and merge propagation are account-driven
- lock and unlock state are owned by the `identifier` service

### AccountBalance

The **AccountBalance** is the current points state of the account. It is composed of total points and locked points.

Locked points are not a separate reward. They represent points that have been reserved for an in-flight operation and are therefore temporarily unavailable for other redemptions.

### Booking

A **Booking** is an immutable points-ledger entry on the account side. Bookings explain how the spendable balance changes over time.

Not all bookings originate from the same flow:
- some are created directly through account-domain booking operations
- some are materialized from transactions after `transaction-core` publishes account transaction events
- some are related to coupon redemption and cancellation flows

### LevelBooking

A **LevelBooking** tracks status-level progression rather than spendable points. It belongs to the account history, but it answers a different question from normal bookings: not "how many redeemable points exist?" but "how did this account move through status logic?"

### Membership

A **Membership** links a user to an account. Membership state is owned by `membership-core`, not by `account-core`.

The account surface still exposes membership operations because accounts are the natural context for those operations. Conceptually, creation is cross-service orchestration, while the membership record itself lives in the membership domain.

### RatingLevel

A **RatingLevel** is an optional account-level override used by `ratingengine` to alter earn and burn behavior for a single account. When present, it can change how balances convert into currency and how transactions are rated.

### AccountTransaction

An **AccountTransaction** is account-linked commercial activity owned by `transaction-core`. Transactions are not stored as account-core ledger entries. Instead, transaction flows can publish events that `account-core` consumes to create the bookings that affect the account balance.

### AccountCoupon

An **AccountCoupon** is a coupon-domain read model shown on the account surface. It represents coupon state as seen by one account: whether a coupon is visible, redeemable, activated, and how often it has already been used.

This concept is owned by `coupon-core`. For the full coupon lifecycle and rule behavior, see [Coupon Service](/usage/coupon-service).

---

## How Accounts Are Shaped

The account surface is controlled by several independent behavior axes. Together they determine what the account can do, how it is resolved, and how its state is interpreted by surrounding services.

### Account Status

Status controls whether the account is usable and how other services should treat it.

| Status | Behavior |
|------|----------|
| `ACTIVE` | The account is the normal target for bookings, memberships, transactions, and redemptions. |
| `LOCKED` | The account still exists, but activity is restricted by fraud or operational state. |
| `INACTIVE` | The account exists historically but is no longer the active target, most notably after a merge. |
| `TERMINATED` | The account is no longer usable. |

### Identifier Mode

Identifier resolution does not follow only one path. Current account flows can resolve identifiers through newer provider-aware paths, while some older behavior still depends on legacy or in-service resolution logic.

The conceptual consequence is simple: "look up an account by identifier" is part of the account surface, but the resolution path is not uniform internally.

### Fraud Lock

Fraud state is an account-level control plane. It does not create a new account status object, but it changes what the account is allowed to do and why the surface may reject or restrict operations.

### Reservation State

Point reservations temporarily move points out of the spendable pool without deleting them from the total balance. This is what makes `lockedPoints` meaningful: the account may have enough total points, but not enough currently spendable points.

### Account Rating-Level Override

An account can optionally be linked to a rating level. That link is interpreted by `ratingengine`, which can use the override to change the conversion or rating settings that would otherwise come from the base program configuration.

### Program Context

Almost every account operation is scoped by program. Program metadata is materialized across services and shapes identifier behavior, transaction context, coupon visibility, membership validation, and rating behavior.

---

## Who Owns What

The Account API surface groups related operations in one place, but ownership is distributed across specialized services.

```mermaid
flowchart LR
    C[Client] --> A[Account API Surface]

    A -->|account create/read/details\nbookings\nmerge\nfraud\nidentifier attach\nbalance reservation| AC[account-core]
    A -->|membership read/create\nupdate/delete| MC[membership-core]
    A -->|transaction preview\nsearch\ncreate\nattach| TC[transaction-core]
    A -->|account coupons\ncoupon redemption history| CC[coupon-core]
    A -->|identifier lock/unlock\nissuer lookup| ID[identifier]
    A -->|currency balance\naccount rating level| RE[ratingengine]
```

The key point is that path grouping does not imply a single system of record. The account surface is a federated facade over several domain owners.

---

## Account Creation And Identity Attachment

Account creation establishes the loyalty container. From that point on, identifiers can be attached so the account can be resolved by external codes, cards, or aliases.

The attachment path is split deliberately. `account-core` owns the account-side intent: create the account, associate identifiers, and emit the corresponding account events. The `identifier` service then consumes those events and persists the identifier-side state, including who the identifier belongs to and whether it is currently active or locked.

```mermaid
sequenceDiagram
    participant Client
    participant AccountAPI as Account API
    participant AccountCore as account-core
    participant Identifier as identifier

    Client->>AccountAPI: create account / attach identifier
    AccountAPI->>AccountCore: create account and emit account-side changes
    AccountCore-->>Identifier: account and identifier events
    Identifier->>Identifier: persist identifier ownership and state
    AccountCore-->>AccountAPI: account aggregate becomes readable
    AccountAPI-->>Client: account and details reads
```

That is why identifier behavior on the account surface should be understood as a coordinated flow rather than a single-service CRUD operation.

## Account Read And Composite Details

The plain account read is the core state of the account itself. The details read is the enriched view that combines the core account projection with related context that clients usually need at the same time.

This distinction matters because the details response is not introducing a second account record. It is taking the current account aggregate and composing it with identifiers, level context, membership snapshot data, and balance-related state into one client-facing view.

```mermaid
flowchart TD
    AG[Account Aggregate]
    ID[Identifiers]
    LV[Current Level Context]
    MS[Membership Snapshot]
    BL[Balance State]

    AG --> D[AccountDetails Response]
    ID --> D
    LV --> D
    MS --> D
    BL --> D
```

The right mental model is: the aggregate is the current account projection, and `AccountDetails` is the assembled read model clients consume.

## Balance And Reservation Flow

Point balance lives in `account-core`. That includes both total points and currently locked points.

Reservations matter because some flows need to hold points before finalizing a redemption. In those cases, `account-core` reserves the points, which reduces spendable balance without deleting the points entirely. Currency balance is then derived from that account-side state by delegating conversion to `ratingengine`.

If the account has a rating-level override, the conversion outcome may differ from the base program-level conversion logic.

```mermaid
sequenceDiagram
    participant Client
    participant AccountAPI as Account API
    participant AccountCore as account-core
    participant RatingEngine as ratingengine

    Client->>AccountAPI: get balance / reserve points / get currency balance
    AccountAPI->>AccountCore: read balance or reserve points
    AccountCore-->>AccountAPI: points and locked points
    AccountAPI->>RatingEngine: convert points to currency
    RatingEngine-->>AccountAPI: currency amount using program config and optional account override
    AccountAPI-->>Client: points, locked points, or converted balance
```

Two operational caveats follow from this design:
- reservation is lock-based and sensitive to short-lived coordination
- unlock and downstream consistency depend on asynchronous processing paths, not only on the initial HTTP call

## Booking And Transaction Materialization

Bookings are the account-side ledger. They explain how the account balance changed, but they are not the same thing as transactions.

Transactions are owned by `transaction-core`. A transaction can be previewed, searched, created, or attached to an account there. Once a transaction is successfully rated and accepted, `transaction-core` publishes an account transaction event. `account-core` consumes that event and materializes the corresponding bookings into the account aggregate.

On the account surface, "attach transaction" is best understood as incentivizing or associating an existing transaction to an account and then letting the account side produce the resulting ledger entries.

```mermaid
sequenceDiagram
    participant Client
    participant TransactionSurface as Account Transaction Surface
    participant TransactionCore as transaction-core
    participant AccountCore as account-core

    Client->>TransactionSurface: preview / create / attach transaction
    TransactionSurface->>TransactionCore: validate and rate
    TransactionCore-->>AccountCore: publish account transaction event
    AccountCore->>AccountCore: create bookings in account aggregate
    AccountCore-->>Client: updated account-side ledger becomes readable
```

This is one of the clearest examples of why the account surface should be read as a federated system: the transaction owner and the booking owner are not the same service.

## Membership Lifecycle

Membership state is owned by `membership-core`. The account surface exposes membership operations because the account is the natural context in which those operations are performed.

The create path is cross-service. Before creating a membership, `membership-core` validates and resolves the account through `account-core`. After that, membership persistence proceeds through membership-owned asynchronous handling. Reads, updates, and deletes remain membership-owned operations over membership state.

```mermaid
sequenceDiagram
    participant Client
    participant AccountAPI as Account API
    participant MembershipCore as membership-core
    participant AccountCore as account-core

    Client->>AccountAPI: create membership
    AccountAPI->>MembershipCore: create membership request
    MembershipCore->>AccountCore: validate and resolve account
    AccountCore-->>MembershipCore: canonical account result
    MembershipCore-->>MembershipCore: publish membership event
    MembershipCore->>MembershipCore: persist membership state
    MembershipCore-->>Client: membership becomes visible after async persistence
```

The practical consequence is that immediate read-after-write assumptions are unsafe for some membership flows.

## Merge Flow

Merge is a first-class `account-core` operation. The primary account survives. The secondary account is inactivated and its relevant state is transferred or replayed onto the primary.

That includes identifiers, bookings, level bookings, fraud context, and merge metadata. Because this is a stateful domain operation with side effects across the aggregate, merge uses locks and asynchronous snapshot or event processing to complete safely.

```mermaid
flowchart TD
    P[Primary Account]
    S[Secondary Account]

    P --> V[Validate merge]
    S --> V
    V --> L[Lock both accounts]
    L --> T[Transfer identifiers and replay state]
    T --> I[Mark secondary inactive]
    I --> U[Publish events and update aggregate]
```

The right conceptual model is not "copy fields from one account to another." It is "execute a controlled domain transition that re-homes account state."

## Account Coupons As Related Account Activity

Account coupon listing and coupon redemption history appear on the Account API surface because they are highly relevant when viewing account activity. But they remain coupon-owned concepts and coupon-owned data.

From the account perspective, these responses answer questions such as:
- which coupons are currently visible or redeemable for this account?
- which coupon redemptions has this account already performed?

They should not be described as the generic account ledger. They are a coupon-domain view attached to an account context. For coupon lifecycle, rules, visibility, and redemption behavior, see [Coupon Service](/usage/coupon-service).

---

## Entity Relationships

```mermaid
erDiagram
    Account {
        string id
        string status
        string program
    }

    Identifier {
        string id
        string code
        string status
    }

    AccountBalance {
        number points
        number lockedPoints
    }

    Booking {
        string bookingId
        string bookingType
        number points
    }

    LevelBooking {
        string bookingId
        string level
        string reason
    }

    Membership {
        string membershipId
        string userId
        string memberRole
    }

    RatingLevel {
        string id
        string description
    }

    AccountTransaction {
        string transactionId
        string transactionType
        number amount
    }

    AccountCoupon {
        string accountCouponId
        string couponId
        bool redeemable
    }

    Fraud {
        string status
        string reason
    }

    Account ||--o{ Identifier : "linked with"
    Account ||--|| AccountBalance : "has"
    Account ||--o{ Booking : "records"
    Account ||--o{ LevelBooking : "progresses through"
    Account ||--o{ Membership : "is joined by"
    Account ||--o| RatingLevel : "may override with"
    Account ||--o{ AccountTransaction : "is referenced by"
    Account ||--o{ AccountCoupon : "is offered"
    Account ||--o| Fraud : "may carry"
```

---

## Integration Points And Gotchas

- The Account API is a federated facade. Path grouping does not imply one owning service.
- `membership-core` validates against `account-core` during membership creation, but membership reads and updates remain membership-owned.
- Transaction preview and creation live in `transaction-core`, while account bookings are materialized later in `account-core`.
- Account-coupon history is coupon redemption history, not the generic account ledger.
- Identifier lock state is identifier-owned, while account association is propagated from account-driven events.
- Currency balance depends on `ratingengine` and can change when an account rating-level override is present.
- Reservation and some rating-level writes depend on locks or asynchronous event materialization, so immediate consistency is not guaranteed.
- The current account surface is mixed-version internally. It should not be described as a clean, fully v3 domain.
