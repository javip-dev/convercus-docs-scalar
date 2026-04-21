# Couponing Blueprint

Use this blueprint when a channel needs the high-level lifecycle for assigned or dynamically visible coupons.

## Flow Overview

```mermaid
sequenceDiagram
    participant CH as Checkout / App
    participant API as Coupon API
    participant RE as Rule Engine

    CH->>API: List account coupons
    API-->>CH: Visible coupons
    CH->>API: Preview chosen coupon
    API->>RE: Evaluate rules
    RE-->>API: Pass or reason codes
    API-->>CH: Preview result
    CH->>API: Redeem if allowed
```

## Decision Points

- Distinguish visibility from redeemability.
- Use preview when basket-dependent behavior matters.
- Understand whether the coupon is dynamic or campaign-based.
- Understand whether the trigger is manual or transaction-scoped.

## Business Rules and Failure Modes

- Eligibility can fail because of time windows, usage ceilings, account state, or basket composition.
- Reason codes should be treated as business-state explanations, not generic transport failures.
- Batch assignment and promo-code generation are asynchronous administration flows, not immediate per-account guarantees.

## Related Guides

- [Redeem Coupons](/guides/usage/scenarios/redeem-coupons)
- [Coupon Service](/guides/usage/capabilities/coupon-service)
- [Rule Engine](/guides/usage/capabilities/rule-engine)
