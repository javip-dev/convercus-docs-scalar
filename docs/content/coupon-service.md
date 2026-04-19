# Coupons

A coupon in Convercus is a configurable benefit that can be issued to accounts, redeemed against rules, and distributed either by explicit assignment or by evaluating every account at runtime. Coupons support discounts, rewards, and transaction-triggered flows. For the full API surface, see the [Coupon API reference](/coupon).

---

## Core Entities

These are the building blocks of the coupon domain. Understanding what each one represents is the prerequisite for everything else.

### Coupon

The **Coupon** is the definition — the template shared across all accounts. It declares what the benefit is, how it can be redeemed, who can see it, and which rules govern eligibility. No account-specific state lives here.

A coupon definition answers four questions:
- Who gets it? → Assignation Type
- What triggers redemption? → Trigger
- What does redemption produce? → Usage Type
- Under what conditions? → Rules attached to the coupon

### AccountCoupon

An **AccountCoupon** is the coupon as it exists for one account. It carries account-specific state: whether the coupon is visible to that account, how many times it has been redeemed, whether it has been activated, and whether it is currently redeemable.

When an account requests their coupon list, they receive `AccountCoupon` records — not raw `Coupon` definitions.

### PromoCode

A **PromoCode** is a distributable code tied to a coupon. Instead of looking up an account coupon by ID, a redeemer presents the code. The coupon service resolves the code to the underlying coupon and applies the same eligibility rules.

Codes come in two forms:
- **Generic** — one code shared across any number of redemptions
- **Unique batch** — a set of one-time codes generated or uploaded for a campaign

### BatchAccountCouponAssign

A **BatchAccountCouponAssign** is an asynchronous job that assigns a campaign coupon to many accounts at once. It is accepted synchronously (the API returns a batch ID immediately) but executes and resolves asynchronously. Progress and per-account errors are available through the batch status endpoints.

---

## How Coupons Are Configured

Every coupon is shaped by three independent configuration axes. Together they determine who sees the coupon, what can trigger a redemption, and what the redemption produces.

### Assignation Type

Controls who can see and use the coupon.

```mermaid
flowchart LR
    C[Coupon Definition]

    C -->|DYNAMIC| D[Evaluated for every account\nat runtime — no explicit\nassignment required]
    C -->|CAMPAIGN| A[Explicitly assigned to\na selected set of accounts]

    A --> B[Account must be in\nthe assignment list\nto see the coupon]
    D --> E[Account sees the coupon\nif rule conditions pass]
```

| Type | Behavior |
|------|----------|
| `DYNAMIC` | The coupon is evaluated against every account. Visibility depends entirely on whether rule conditions pass. No assignment step is needed or allowed. |
| `CAMPAIGN` | The coupon is invisible to accounts unless they have been explicitly assigned to it. Assignment can be done one account at a time or via a batch job. |

### Trigger

Controls what initiates the redemption.

| Trigger | Behavior |
|---------|----------|
| `MANUAL` | Redemption is initiated by an explicit API call — by the account holder, a POS system, or any client with appropriate access. |
| `TRANSACTION` | Redemption is initiated automatically when a qualifying transaction event is processed. Manual redemption calls are rejected. |

### Usage Type

Controls what the redemption produces.

| Usage Type | What it does |
|------------|-------------|
| `REWARD` | Grants a reward to the account (points, a gift, or another benefit defined in the redeem action). |
| `DISCOUNT` | Applies a discount value — typically consumed at checkout to reduce an order total. |

---

## How Rules Shape Coupon Behavior

The coupon service does not evaluate eligibility itself. It delegates condition evaluation to the **Rule Engine** — a separate service that resolves account-level values (balance, status, membership, redemption counts) and checks them against the conditions attached to a coupon.

The rule engine is called at two distinct points in a coupon's life.

### Visibility Check

Before returning an `AccountCoupon` in a listing, the coupon service asks the rule engine whether the conditions for showing the coupon to this account are met.

```mermaid
sequenceDiagram
    participant Client
    participant CouponService as Coupon Service
    participant RuleEngine as Rule Engine
    participant AccountCore as Account Core
    participant CouponCore as Coupon Core (counts)

    Client->>CouponService: GET account coupons
    CouponService->>RuleEngine: evaluate visibility conditions
    RuleEngine->>AccountCore: resolve balance, status level
    RuleEngine->>CouponCore: resolve redemption counts
    RuleEngine-->>CouponService: pass / fail + reason codes
    CouponService-->>Client: filtered AccountCoupon list
```

Coupons whose visibility conditions fail are excluded from the list silently — the account does not see them.

### Redemption Check

When a redemption is requested, the rule engine is called again against the redemption conditions. These may overlap with visibility conditions or be stricter.

```mermaid
sequenceDiagram
    participant Client
    participant CouponService as Coupon Service
    participant RuleEngine as Rule Engine

    Client->>CouponService: PATCH redeem coupon
    CouponService->>RuleEngine: evaluate redemption conditions
    RuleEngine-->>CouponService: all conditions met / failed conditions
    alt All conditions met
        CouponService-->>Client: redemption confirmed
    else Conditions failed
        CouponService-->>Client: 400 + reason codes
    end
```

> **Reason codes are business-state signals, not transport errors.**
> When redemption is blocked, the response includes condition detail codes such as `NOT_YET_REDEEMABLE`, `NO_MORE_REDEEM_BY_ACCOUNT`, `NO_MORE_REDEEM_BY_PROGRAM`, `ACCOUNT_NOT_HAVE_ENOUGH_POINTS`, or `WRONG_INTERACTION_POINT`. These tell the client *why* redemption failed so it can show the account a meaningful message or guide them to satisfy the missing condition — not generic retry advice.

---

## Coupon Lifecycle

The path from coupon definition to a completed redemption depends on the assignation type and whether the coupon requires activation.

```mermaid
flowchart TD
    A[Define Coupon] --> B{Assignation Type}

    B -->|CAMPAIGN| C[Assign to accounts\none-by-one or via batch]
    B -->|DYNAMIC| D[AccountCoupon is\nautomatically available\nto all accounts]

    C --> E{Activatable?}
    D --> F[Visibility rules\nevaluated at read time]

    E -->|Yes| G[Account must activate\nbefore redemption]
    E -->|No| H[AccountCoupon is ready]

    G --> I[AccountCoupon active]
    H --> I
    F --> I

    I --> J[Optional: preview\nredemption outcome]
    J --> K[Redeem\nRule Engine evaluates conditions]
    K --> L{Conditions met?}

    L -->|Yes| M[Redemption recorded\nReward or discount applied]
    L -->|No| N[Blocked — reason codes returned]

    M --> O[Optional: cancel redemption]
```

---

## Entity Relationships

```mermaid
erDiagram
    Coupon {
        string id
        string assignationType
        string trigger
        string usageType
    }

    AccountCoupon {
        string id
        string accountId
        bool redeemable
        bool activated
        int redemptionCount
    }

    PromoCode {
        string id
        string code
        string type
    }

    BatchAccountCouponAssign {
        string id
        string status
        int total
        int processed
    }

    RuleEngine {
        string conditionType
        string reasonCode
    }

    Coupon ||--o{ AccountCoupon : "instantiated as"
    Coupon ||--o{ PromoCode : "distributed via"
    BatchAccountCouponAssign }o--|| Coupon : "assigns"
    BatchAccountCouponAssign ||--o{ AccountCoupon : "creates"
    Coupon ||--o{ RuleEngine : "conditions evaluated by"
    AccountCoupon ||--o{ RuleEngine : "eligibility checked by"
```
