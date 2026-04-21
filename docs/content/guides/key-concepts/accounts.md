# Account

An **Account** is the durable loyalty container in Convercus. It is the object used for balances, bookings, transactions, memberships, and account-facing coupon views.

## Why It Matters

Most loyalty flows start from the account or from one of its identifiers. If a checkout, app, or support workflow needs to earn points, spend points, inspect balance, or show account coupons, the account is usually the anchor object.

The published account lifecycle states are:

- `ACTIVE`
- `INACTIVE`
- `LOCKED`
- `TERMINATED`

## How It Relates To Other Concepts

- **Identifier**: Identifiers are account-scoped lookup handles used to resolve the account.
- **User**: User data is separate from the account. The account is not the personal profile.
- **Membership**: Membership links a user to an account and carries relationship and opt-in state.
- **Transaction**: Account-linked transactions use the account as the loyalty target.
- **Booking**: Bookings reflect point movements on the account.
- **Coupon**: Account-facing coupon views show what this account can currently see, activate, preview, or redeem.

## What Integrators Usually Do With It

- create an account as the loyalty container
- resolve an account from an identifier
- read account status before continuing a loyalty flow
- inspect balances and account details
- create or manage memberships in account context
- use account-linked transaction and coupon flows

Accounts can exist without a linked user profile. That makes account-first onboarding possible for programs that allow anonymous or not-yet-registered loyalty usage.

## Related Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer-at-pos-or-checkout)
- [Account API reference](/account)
