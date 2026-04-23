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

Recommended order:

1. Identify the account first.
2. List account-facing coupons.
3. Select the account coupon or redeemable candidate.
4. Activate only when the coupon is activatable and not already activated.
5. Preview when basket or account context matters.
6. Redeem only when the preview or current state says it is redeemable.
7. Surface reason codes as business-state feedback.
8. Cancel redemption only for supported support or reversal flows.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | List visible account coupons | `GET /v2/accounts/{accountid}/accountcoupons` | Account-scoped coupon view. Use to show visible coupons, activation state, redeemability, usage limits, and reason codes when present. |
| 2 | Read account coupon details | `GET /v2/accountcoupons/{accountcouponid}` or `GET /v3/accountcoupons/{redeemableId}` | Use when the client needs the current state for one selected coupon or redeemable. |
| 3 | Activate account coupon | `PATCH /v2/accountcoupons/{accountcouponid}/activation` | Use only when `activatable` is true. Activation state is not relevant for every coupon. |
| 4 | Preview redemption | `PATCH /v2/accountcoupons/{accountcouponid}/preview` or `PATCH /v3/accountcoupons/{redeemableId}/preview` | Validate redemption without committing it. Use basket or transaction context when eligibility depends on the current cart. |
| 5 | Redeem coupon | `PATCH /v2/accountcoupons/{accountcouponid}` or `PATCH /v3/accountcoupons/{redeemableId}` | Commit the redemption. Treat failed conditions as business-state results, not generic transport failures. |
| 6 | Cancel redemption | `DELETE /v3/accountcoupons/{redemptionId}` | Use only when the integration has a valid redemption id and the support or reversal flow requires cancellation. |

## Key Decisions

### Is visibility the same as redeemability?

No. A coupon can be visible to the account and still fail current redemption checks because of timing, usage, basket, or account-state constraints.

### When should preview be used?

Use preview when the checkout needs to know what the coupon would do before committing the redemption. That is especially useful when the current basket determines eligibility or discount effect.

### What should the client surface to operators or customers?

Surface blocked-state explanations when available. Coupon failure is often a business-rule outcome, not a transport failure.

### Does every coupon need activation?

No. Activate only when the account coupon is activatable and the current state is not already activated.

### Is preview a reservation?

No. Preview validates expected behavior without committing redemption or reserving the outcome.

### Can transaction-triggered coupons be redeemed manually?

Do not force transaction-triggered coupons through manual redemption. If the coupon depends on transaction or product context, use the transaction-oriented flow that supplies that context.

### Do promo codes bypass account-coupon rules?

No. Promo-code and account-coupon identifiers converge on the same eligibility model. The identifier changes how the candidate is resolved, not the underlying business rules.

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
