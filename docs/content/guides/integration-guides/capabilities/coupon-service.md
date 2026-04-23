# Coupon Service

The Coupon service lets you define redeemable offers, distribute them to accounts, resolve promo codes, and execute or preview redemption flows. Coupons can be assigned directly to accounts or resolved dynamically through rules at runtime. For the full contract surface, see the [Coupon API reference](/coupon).

## What This Capability Does

Use the Coupon service when you need to:

- create and manage a coupon catalog
- assign campaign coupons to one account or many accounts
- expose account-facing coupon views
- activate, preview, redeem, or cancel account coupons
- distribute generic or unique promo codes
- understand why a coupon is visible, blocked, or no longer redeemable

## Key Concepts

### Assignation type

Assignation type determines how an account becomes eligible to see a coupon.

| Type | What it means for clients |
|---|---|
| `DYNAMIC` | The coupon is evaluated for accounts at read time. Visibility depends on rule conditions rather than an explicit assignment record. |
| `CAMPAIGN` | The coupon must be assigned before the account can use it. Assignment can happen one account at a time or through an asynchronous batch. |

### Trigger

Trigger determines how redemption starts.

| Trigger | What it means for clients |
|---|---|
| `MANUAL` | A client explicitly calls a coupon redemption endpoint. |
| `TRANSACTION` | Redemption depends on transaction context. Manual redemption is not the right path for these coupons. |

### Usage type

Usage type determines what redemption produces.

| Usage type | Typical effect |
|---|---|
| `REWARD` | Grants a reward or incentive outcome to the account. |
| `DISCOUNT` | Applies a discount-style benefit to the qualifying flow. |

### Rules

Coupon visibility and redeemability are driven by conditions. Those conditions can affect:

- whether the account sees the coupon at all
- whether the account can redeem it right now
- which reason codes are returned when redemption is blocked

For the condition model itself, see [Rule Engine](/guides/usage/capabilities/rule-engine).

## Core Entities Clients Need To Understand

### Coupon

The coupon is the reusable offer definition. It describes the benefit, assignation model, trigger, usage type, and conditions.

### AccountCoupon

The account coupon is the account-scoped view of a coupon. It carries the state clients usually care about at runtime, such as activation and current redeemability.

### PromoCode

A promo code is another way to resolve the same coupon behavior. It may be:

- generic, where one code is shared
- unique, where a batch creates one-time codes

### BatchAccountCouponAssign

A batch assignment is the asynchronous job used to distribute a campaign coupon to many accounts. Clients use the batch status and message endpoints to track progress and inspect errors.

## Common Workflows

### Define and publish a coupon

Create the coupon with the assignation type, trigger, usage type, and conditions that match the intended campaign. Once active, the coupon can become visible either through direct assignment or through dynamic evaluation.

### Assign a campaign coupon

Campaign coupons can be assigned:

- one account at a time
- through an asynchronous batch
- through a score-based batch when the selection comes from analytics data

Treat batch assignment as a submit-and-poll workflow rather than a single synchronous operation.

### Preview, activate, redeem, and cancel

The account-facing runtime flow typically looks like this:

```mermaid
flowchart TD
    A[Resolve account coupon or promo code] --> B{Activatable?}
    B -->|Yes| C[Activate when required]
    B -->|No| D[Continue]
    C --> D
    D --> E[Optional preview]
    E --> F[Redeem]
    F --> G{Conditions satisfied?}
    G -->|Yes| H[Redemption succeeds]
    G -->|No| I[Reason codes explain why]
    H --> J[Optional cancellation]
```

Preview is useful when you want to check the same validations without committing the redemption.

### Use promo-code distributions

Use generic promo codes when one code can be reused. Use unique-code batches when each redemption needs an individual code or a pre-generated campaign list.

## Client-Relevant Caveats and Constraints

- Visibility and redemption are not the same check. A coupon can be visible but still fail at redeem time because redeem-specific conditions are stricter.
- Reason codes are business-state signals. When redemption fails, inspect the returned detail codes rather than treating the result as a generic retry scenario.
- Batch assignment and unique-code generation are asynchronous. A successful create call means the batch started, not that all rows or codes are finished.
- Transaction-scoped coupons need transaction context. If a coupon depends on transaction or product conditions, use the transaction-oriented flow instead of treating it like a normal manual coupon.
- Activation applies only to activatable coupons. Not every account coupon needs that extra step.
- Promo-code resolution and account-coupon resolution converge on the same eligibility model. Different identifiers do not bypass the underlying rules.

## Related Reference and Next Steps

- [Coupon API reference](/coupon) for endpoints and schemas
- [Redeem Coupons](/guides/usage/scenarios/redeem-coupons) for the checkout-facing coupon flow
- [Rule Engine](/guides/usage/capabilities/rule-engine) for the condition model and reason-code behavior
- [Account Service](/guides/usage/capabilities/account-service) for the account-facing surface that exposes account coupons and related views
