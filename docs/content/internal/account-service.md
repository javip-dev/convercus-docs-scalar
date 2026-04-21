# Account Service

The Account API surface is a `federated API surface` for loyalty-account state, identifiers, memberships, balances, transactions, and account-linked coupon views. The public contract looks like one coherent account product, but the real implementation is composed across `account-core`, `membership-core`, `transaction-core`, `coupon-core`, `identifier`, and `ratingengine`. For the contract surface, see the [Account API reference](/account).

## Service or Surface Summary

The account surface exists to present one account-centric entry point for the operations an integrator or internal maintainer associates with loyalty accounts.

Its primary responsibilities are:

- create and read account state
- resolve identifiers and attach new identifiers
- expose composite account details and balances
- manage fraud and merge flows
- expose account bookings, level bookings, and history
- surface membership operations in account context
- surface account-linked transaction and coupon views
- expose account-level rating-link and balance-conversion behavior

This is not a single-owner service. It is a grouped surface over several domain owners that share the same account context.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> AccountSurface[Account API surface]

    AccountSurface --> AccountCore[account-core]
    AccountSurface --> MembershipCore[membership-core]
    AccountSurface --> TransactionCore[transaction-core]
    AccountSurface --> CouponCore[coupon-core]
    AccountSurface --> Identifier[identifier]
    AccountSurface --> RatingEngine[ratingengine]
```

The architecture shape is:

- `account-core` owns account state, identifier linkage intent, bookings, merges, reservations, and aggregate reads
- `membership-core` owns membership records even when paths are grouped under account
- `transaction-core` owns transaction booking, preview, search, and transaction-originated events
- `coupon-core` owns coupon and account-coupon state that appears in account context
- `identifier` owns identifier generation, lock state, and issuer-facing lookup behavior
- `ratingengine` owns account-level rating overrides and point-to-currency conversion logic

## What This Surface Owns

The account surface owns the account-oriented API composition. It does not turn every grouped path into a single local source of truth.

What it effectively owns is:

- account-first route grouping and the mental model presented to clients
- composite reads such as account details
- orchestration that resolves an account context and delegates to the correct domain owner
- consistent account-scoped navigation for balances, memberships, transactions, and coupons

## Ownership and Boundaries

The operational split is:

- `account-core`: source of truth for account records, bookings, level bookings, merges, point reservations, and account aggregates
- `membership-core`: source of truth for membership persistence and membership lifecycle
- `transaction-core`: source of truth for transaction booking, preview, and search
- `coupon-core`: source of truth for account-coupon state and redemption history
- `identifier`: source of truth for identifier generation, assignment state, and lock or unlock behavior
- `ratingengine`: source of truth for rating-level linking and currency conversion behavior

That split matters because several paths that look like local CRUD are actually coordination points:

- membership creation and updates are membership-owned and can complete asynchronously
- transaction writes and the bookings they eventually produce are not the same data model
- currency balance is derived through rating logic, not a separately persisted account-currency ledger
- account-coupon views are coupon-owned read models attached to account context

## Contract-Visible Behavior vs Implementation-Backed Behavior

Contract-visible behavior from the spec:

- create, read, and inspect account details
- manage identifiers, balances, bookings, fraud, merges, and account status-adjacent operations
- create, update, read, and delete memberships in account context
- preview, create, and search account transactions
- read account-coupon and coupon-redemption views

Implementation-backed behavior from repo evidence:

- account details are a composite read built from account-owned aggregate state plus adjacent domain data
- membership creation publishes a `MEMBERSHIP_CREATED` event and becomes fully readable later through membership persistence
- transaction flows publish account transaction events that `account-core` materializes into booking views
- point reservation depends on short-lived Redis-backed locks and explicit unlock handling
- identifier behavior can follow configured or legacy resolution paths rather than one uniform implementation

## Core Entities and Read Models

### Account

The account is the durable loyalty container. It is the stable identity that balances, identifiers, memberships, transactions, and coupons attach to.

Its main business states are:

- `ACTIVE`
- `LOCKED`
- `INACTIVE`
- `TERMINATED`

### AccountAggregate

The account aggregate is the account-owned internal projection of current state. It combines the account, balances, identifiers, bookings, level bookings, fraud state, and merge metadata into one read model used by account-owned reads.

### AccountDetails

`AccountDetails` is the enriched composite view clients often want. It is not a second source of truth. It is a composed response that combines account aggregate data with adjacent context such as membership and current level information.

### Identifier

An identifier is an external handle such as a card, code, or alias used to resolve the account. Account flows attach identifiers in account context, but the dedicated `identifier` service owns lock state and generation logic.

This guide stays focused on account-scoped identifier behavior. Bulk identifier generation, batch polling or export, and inventory-style identifier administration are documented under [Account Identifiers](/internal/account-identifiers).

### AccountBalance and Reservation State

The account balance is the points view of the account. Reservation moves points out of the immediately spendable pool without deleting them from the account.

### Booking and LevelBooking

Bookings explain spendable balance changes. Level bookings explain status-level progression. They answer different business questions and should not be conflated.

### Membership

Membership links a user to an account. It is grouped under the account surface because that is where callers expect it, but the membership record itself is membership-owned.

### AccountTransaction

Transactions are commercial activity owned by `transaction-core`. The account surface exposes them in account context, but bookings that later affect account balance are materialized separately on the account side.

### AccountCoupon

Account coupons are coupon-domain read models visible through the account surface. They belong to the coupon domain and should be described as such even when surfaced next to balances or memberships.

## Main Flows

### Account creation and identifier attachment

Account creation establishes the loyalty container. Identifier attachment makes that account resolvable through external codes or cards.

```mermaid
sequenceDiagram
    participant Client
    participant AccountSurface as Account API surface
    participant AccountCore as account-core
    participant Identifier as identifier

    Client->>AccountSurface: create account or attach identifier
    AccountSurface->>AccountCore: create account state and account events
    AccountCore-->>Identifier: account-side identifier events
    Identifier-->>AccountSurface: identifier state converges for later reads
```

The important point is that account-side intent and identifier-side ownership are deliberately split.

If the debugging question is about batch creation, batch progress, or exported identifier files rather than account attachment, move to the [Account Identifiers](/internal/account-identifiers) guide and the [Account Identifiers API reference](/account-identifiers).

### Composite reads and account details

Simple account reads return account-owned state. Details reads return the composed view most clients actually need.

That distinction matters because a details response can lag or differ from the last write in one backing domain while still being correct for the composed system as a whole.

### Balances, reservations, and currency views

Point balance is account-owned. Currency balance is derived from that balance through `ratingengine`.

Operationally:

- point reservations reduce spendable balance without deleting total points
- unlock behavior depends on follow-up processing rather than only on the original request
- currency conversion can differ when the account is linked to a rating-level override

### Booking and transaction materialization

Transactions and bookings are adjacent but different concepts.

```mermaid
sequenceDiagram
    participant Client
    participant AccountSurface as Account API surface
    participant TransactionCore as transaction-core
    participant AccountCore as account-core

    Client->>AccountSurface: preview or create account transaction
    AccountSurface->>TransactionCore: validate, rate, and publish transaction event
    TransactionCore-->>AccountCore: account transaction event
    AccountCore->>AccountCore: materialize booking history and aggregate updates
```

This is one of the most important behavioral splits on the surface: transaction ownership and booking ownership are not the same thing.

### Membership lifecycle in account context

Membership flows belong to `membership-core` even though the routes are grouped under account.

Membership creation is especially important operationally because the request completes after the create event is published, not only after the final membership document is persisted and readable.

## Participating Services and Repositories

### `account-core`

Primary owner of account state, balance, booking, merge, fraud, reservation, and aggregate behavior.

### `membership-core`

Owns membership records, membership validation, anonymous-account checks, and membership lifecycle events.

### `transaction-core`

Owns transaction preview, booking, search, and the account transaction events that eventually produce booking-side changes in account views.

### `coupon-core`

Owns account-coupon state, coupon-redemption views, and the wider coupon lifecycle surfaced next to account context.

### `identifier`

Owns identifier generation, issuer lookup, lock and unlock state, and asynchronous identifier-batch behavior. The dedicated batch and inventory flows are covered in [Account Identifiers](/internal/account-identifiers).

### `ratingengine`

Owns rating-level links and the conversion of point balances into currency amounts.

## Sync vs Async Behavior

Synchronous behavior:

- account reads and most account-owned writes at the API boundary
- identifier resolution during read and write requests
- direct balance reads and direct account aggregate reads
- transaction preview and validation requests

Asynchronous or eventually consistent behavior:

- membership creation and some membership updates
- transaction-created events flowing into account booking projections
- identifier-side convergence after account-side identifier events
- unlock and reservation-related follow-up processing
- downstream views that depend on coupon, transaction, or membership event consumers

The practical consequence is that read-after-write assumptions are safe only for some account-owned paths. Composite and cross-domain reads need more caution.

## Failure Modes and Gotchas

- Account status matters. Some write paths require `ACTIVE` or `LOCKED` state and will reject other lifecycle states.
- Point reservation depends on short-lived locks and follow-up unlock handling, so stale lock situations affect spendable balance behavior more than total balance behavior.
- Membership creation is asynchronous. Do not treat the initial write response as proof that all membership reads have already converged.
- Transactions and bookings should not be treated as interchangeable. A successful transaction-side write becomes account-side booking state later.
- Currency balance is derived from rating logic. It should not be modeled as a separately persisted spendable-currency ledger on the account itself.
- Account-coupon and redemption views are coupon-owned behavior exposed through account context. For coupon lifecycle debugging, use the coupon guides rather than only the account guide.

## Related Specs and Adjacent Domains

- [Account API reference](/account): contract truth for the account surface
- [Account Identifiers](/internal/account-identifiers): internal guide for identifier inventory, batch generation, and batch export behavior
- [Account Identifiers API reference](/account-identifiers): contract truth for the standalone identifier-management surface
- [Coupon Service](/internal/coupon-service): adjacent domain guide for account-coupon ownership and redemption behavior
- [User Service](/internal/user-service): adjacent domain guide for program-scoped user profiles and registration flows
