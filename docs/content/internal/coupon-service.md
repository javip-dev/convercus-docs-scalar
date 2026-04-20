# Coupon Service

The Coupon service is a `domain service` for coupon catalog management, account-coupon assignment, promo-code distribution, and redemption flows across Convercus programs. The public contract looks like one coupon API, but the full internal behavior spans `coupon-core`, `ruleengine`, `account-core`, `analytics`, `resourcestore-core`, program-event synchronization, and downstream consumers such as `transaction-core`. For the contract surface, see the [Coupon API reference](/coupon).

## Service or Surface Summary

The coupon domain is centered on one business capability: define a redeemable benefit and control how it becomes visible, assignable, redeemable, and cancelable.

Its primary responsibilities are:

- create, update, list, verify, terminate, and change coupon status
- manage campaign assignment and dynamic visibility models
- resolve and manage account-coupon state, including activation and redemption
- issue and track promo-code distributions, including generic and unique-code batches
- coordinate rule evaluation before visibility, preview, and redeem actions
- publish coupon and account-coupon state changes that adjacent domains consume

The important internal distinction is that coupon ownership stays in `coupon-core`, but the domain depends on other services for rule evaluation, account context, score-driven assignment, resource storage, and downstream transaction projections.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client or operator] --> API[Coupon API surface]
    API --> CouponCore[coupon-core]

    CouponCore --> RuleEngine[ruleengine]
    CouponCore --> AccountCore[account-core]
    CouponCore --> Analytics[analytics score reports]
    CouponCore --> ResourceStore[resourcestore-core]
    ProgramEvents[program events] --> CouponCore

    CouponCore --> CouponEvents[[coupon and account-coupon events]]
    CouponEvents --> TransactionCore[transaction-core]
```

The architecture shape is:

- `coupon-core` is the write owner for coupon, account-coupon, batch, and promo-code state
- `ruleengine` decides whether conditions pass; coupon does not evaluate conditions locally
- `account-core` resolves account context and supports reservation-style redemption paths when needed
- `analytics` drives score-based assignment batches
- `resourcestore-core` stores coupon images and generated resources
- downstream consumers such as `transaction-core` materialize coupon state for transaction rating flows

## What This Domain Owns

`coupon-core` owns:

- coupon definitions, lifecycle state, and catalog operations
- account-coupon state, including activation flags and redemption counters
- campaign assignment records and asynchronous batch state
- promo-code configuration and promo-code batch state
- redemption, preview, and cancellation orchestration at the coupon-domain boundary
- coupon-domain event publication for downstream consumers

This domain does not own rule evaluation, account balances, transaction booking, or score generation. It coordinates those capabilities, but they remain externally owned.

## Ownership and Boundaries

The operational split is:

- `coupon-core`: source of truth for coupon and account-coupon lifecycle state
- `ruleengine`: source of truth for condition evaluation results and failed-condition detail
- `account-core`: source of truth for account identity, balance, and reservation support used by coupon redemption flows
- `analytics`: source of truth for score-report data used by score-based batch assignment
- `resourcestore-core`: source of truth for stored coupon-image resources
- `transaction-core`: downstream projection consumer of coupon and account-coupon events for transaction flows

That split matters because several endpoints that look like straightforward CRUD or command operations are actually coordination points:

- account-coupon visibility depends on rule evaluation outside the coupon service
- preview and redeem share the same resolution and validation path, but only redeem persists state changes
- batch assignment and promo-code batch creation accept work synchronously and finish asynchronously
- transaction-triggered behavior depends on runtime transaction context that coupon itself does not invent

## Contract-Visible Behavior vs Implementation-Backed Behavior

Contract-visible behavior from the spec:

- coupon catalog operations and status management
- account-coupon detail, code, activation, preview, redeem, and cancel operations
- campaign assignment and assignment-batch endpoints
- promo-code generation, upload, listing, and termination
- image upload and removal

Implementation-backed behavior from repo evidence:

- coupon condition evaluation is delegated to `ruleengine`, including failed-condition detail used in preview and redeem results
- score-based assignment depends on external analytics data rather than only coupon-owned filtering
- preview and redeem share the same core redemption path with a preview flag deciding whether state changes are persisted
- coupon and account-coupon events are consumed by `transaction-core`, so transaction-facing coupon behavior depends on downstream projection convergence
- asynchronous batch work is dispatched after the API accepts the request, so a successful response does not imply completed assignment or generated codes

## Core Entities and Read Models

### Coupon

The coupon is the durable definition of the offer. It carries the assignation model, trigger, usage type, conditions, promo-code mode, image references, and lifecycle status.

The most important modeling axes are:

- `assignationType`: whether visibility is dynamic or campaign-based
- `trigger`: whether redemption is manual or transaction-driven
- `usageType`: what the redemption produces

### AccountCoupon

An account coupon is the coupon as resolved for one account. It is the operational read model used by account-facing flows and carries state such as activation, visibility, redeem counts, and per-account redeemability.

This read model matters because client-facing account-coupon operations do not work on raw coupon definitions. They work on the account-scoped instance or on a resolved promo code.

### PromoCode

A promo code is a distribution mechanism tied to a coupon. Promo codes can be generic or unique-batch based.

Operationally, promo-code flows are part of the same coupon domain, but they add their own asynchronous batch lifecycle and storage concerns.

### BatchAccountCouponAssign

A batch account-coupon assignment is the long-running record for campaign distribution. It stores who started the batch, how many rows were processed, how many completed, and which errors occurred.

This is a batch control-plane object, not a business object that clients redeem directly.

## Main Flows

### Coupon lifecycle

Catalog writes are synchronous at the API boundary but still depend on downstream consumers to converge around the new coupon state.

The core path is:

1. validate coupon shape, lifecycle constraints, and supporting content
2. store or update coupon-owned state in `coupon-core`
3. emit coupon-domain events for adjacent consumers
4. let downstream consumers such as transaction-facing projections converge

### Visibility, lookup, and code resolution

Account-coupon reads and detail lookups resolve the redeemable from one of several identifiers, then decide whether the caller can actually use or even see the coupon.

```mermaid
sequenceDiagram
    participant Client
    participant CouponService as Coupon Service
    participant RuleEngine as Rule Engine

    Client->>CouponService: list or resolve account coupon
    CouponService->>RuleEngine: evaluate visibility conditions
    RuleEngine-->>CouponService: pass or failed conditions
    CouponService-->>Client: visible account coupon view or filtered result
```

The key point is that coupon visibility is not a pure read from coupon-owned state. It is a read plus external evaluation.

### Preview, redeem, activate, and cancel

Preview and redeem share the same resolution and validation path. The preview call runs the validation path without committing the final state transition.

```mermaid
sequenceDiagram
    participant Client
    participant CouponService as Coupon Service
    participant RuleEngine as Rule Engine
    participant AccountCore as Account Core
    participant Downstream as Downstream Consumers

    Client->>CouponService: preview or redeem
    CouponService->>RuleEngine: evaluate redeem conditions
    RuleEngine-->>CouponService: pass or failed-condition details
    alt Reservation or account checks are required
        CouponService->>AccountCore: resolve account context or reserve points
        AccountCore-->>CouponService: result
    end
    alt Preview
        CouponService-->>Client: validation result only
    else Redeem or cancel
        CouponService->>Downstream: publish coupon-domain events
        CouponService-->>Client: committed state change
    end
```

Operational caveats:

- activation only applies to activatable coupons
- failed-condition details come from `ruleengine`, not from local coupon heuristics
- transaction-driven conditions need transaction context; the same coupon cannot be treated as if manual and transaction triggers were interchangeable

### Batch assignment and promo-code batches

Campaign distribution and unique-code generation are asynchronous control-plane flows.

The API accepts the request, creates the batch record, and then dispatches the actual work. Progress and errors are inspected through status and message endpoints later. Score-based batches add an upstream dependency on analytics data before account-coupon creation can proceed.

## Participating Services and Repositories

### `coupon-core`

Primary owner of the domain. Hosts coupon, account-coupon, batch-assignment, promo-code, image, and redemption controllers and the domain services behind them.

### `ruleengine`

Evaluates coupon conditions for visibility, redemption, and bulk use cases. It resolves the external domain values that coupon conditions depend on and returns either a pass result or failed-condition detail.

### `account-core`

Supplies account identity and reservation-oriented behavior used by coupon redemption paths. Coupon relies on account-owned state instead of owning balance logic locally.

### `analytics`

Provides the score-report data used by score-driven batch assignment. Without that upstream dataset, score-based assignment is only a request shape, not executable work.

### `resourcestore-core`

Stores coupon images and generated resources referenced by coupon content and batch-related outputs.

### `transaction-core`

Consumes coupon and account-coupon events so transaction rating flows can project and use current coupon state. That makes some coupon behavior client-visible only after downstream convergence.

## Sync vs Async Behavior

Synchronous behavior:

- coupon create, update, list, read, verify, and status-change requests at the API boundary
- account-coupon detail, code lookup, activation, preview, redeem, and cancel request handling
- rule-evaluation calls made inline during visibility and redemption checks

Asynchronous or eventually consistent behavior:

- campaign assignment batches
- score-based assignment batches
- promo-code batch generation and upload processing
- notification dispatch triggered by batches
- downstream coupon-state consumption in adjacent services such as transaction flows

The practical consequence is that a `202`-style acceptance mental model is required for batch flows even when the HTTP call returns successfully and immediately.

## Failure Modes and Gotchas

- Batch assignment and promo-code batch requests are not completion signals. They only confirm that the batch was accepted and recorded.
- `ruleengine` uses AND semantics across matching conditions. A condition list is not treated as "any condition may pass."
- Transaction-scoped conditions need transaction context. On a manual flow, those conditions degrade into evaluation errors rather than silently passing.
- Preview should be treated as a validation path, not a soft redemption. It does not commit redemption state.
- Failed-condition detail is the business-state explanation clients and operators should inspect first; generic HTTP success or failure alone is not enough to understand redemption outcomes.

## Related Specs and Adjacent Domains

- [Coupon API reference](/coupon): contract truth for coupon routes and schemas
- [Rule Engine](/usage/rule-engine): external explanation of the condition model and failed-condition semantics
- [Account Service](/internal/account-service): adjacent federated surface that exposes coupon-domain read models in account context

