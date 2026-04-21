# Redeem Coupons

## What This Scenario Covers

Use this page when a checkout or customer channel needs to show, validate, activate, preview, or redeem coupons attached to an account.

## When To Use It

Use this scenario when:

- a customer selects a coupon during checkout
- a client needs to preview whether a coupon can be used right now
- a channel needs to distinguish between visible coupons and redeemable coupons

## Actors and Inputs

- identified account context
- candidate coupon or account-coupon id
- transaction or basket context when redemption depends on current cart contents
- interaction and program context

## Recommended Flow

```mermaid
flowchart TD
    A[Account identified] --> B[List visible account coupons]
    B --> C[Select candidate coupon]
    C --> D{Activation needed?}
    D -->|Yes| E[Activate account coupon]
    D -->|No| F[Continue]
    E --> F
    F --> G[Preview or validate against current basket]
    G --> H{Redeemable now?}
    H -->|No| I[Show reason or blocked state]
    H -->|Yes| J[Redeem in transaction flow]
```

## Key Decisions

### Is visibility the same as redeemability?

No. A coupon can be visible to the account and still fail current redemption checks because of timing, usage, basket, or account-state constraints.

### When should preview be used?

Use preview when the checkout needs to know what the coupon would do before committing the redemption. That is especially useful when the current basket determines eligibility or discount effect.

### What should the client surface to operators or customers?

Surface blocked-state explanations when available. Coupon failure is often a business-rule outcome, not a transport failure.

## Failure Modes and Edge Cases

- Dynamic and campaign coupons behave differently for visibility.
- Manual and transaction-triggered coupons should not be treated as interchangeable redemption paths.
- Basket-dependent rules can allow a coupon to appear but block it for the current cart.
- Usage ceilings, validity windows, and rule-engine checks can all block redemption even when the coupon exists on the account.

## Related Capability Guides

- [Coupon Service](/guides/usage/capabilities/coupon-service)
- [Rule Engine](/guides/usage/capabilities/rule-engine)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [Coupon API reference](/coupon)
- [Account API reference](/account)
