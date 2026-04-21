# Coupons

A **Coupon** is a redeemable offer definition in Convercus. At runtime, clients often interact with the account-scoped coupon view rather than only the base coupon definition.

## Why It Matters

Coupon flows are not just about whether an offer exists. Integrations usually need to know whether a coupon is visible to an account, whether it can be activated, whether it is redeemable right now, and whether the current transaction or basket context allows it.

## How It Relates To Other Concepts

- **Account coupon**: The account-scoped view is what a client usually reads when showing coupon state to a specific account.
- **Account**: Coupon visibility and redemption are evaluated in account context.
- **Transaction**: Some coupons are transaction-triggered and need transaction context rather than a standalone manual redemption path.
- **Rule evaluation**: Visibility and redeemability are not always the same check.

## What Integrators Usually Do With It

- define and manage coupon catalog entries
- assign campaign coupons to accounts
- resolve promo codes or account coupons
- activate a coupon when the flow requires it
- preview redemption before committing it
- redeem or cancel coupon usage

The published guides distinguish several client-relevant dimensions:

- **Assignation type**: `DYNAMIC` or `CAMPAIGN`
- **Trigger**: `MANUAL` or `TRANSACTION`

Do not assume every visible coupon is currently redeemable, and do not assume every coupon requires activation.

## Related Guides

- [Coupon Service](/guides/usage/capabilities/coupon-service)
- [Redeem Coupons](/guides/usage/scenarios/redeem-coupons)
- [Coupon API reference](/coupon)
