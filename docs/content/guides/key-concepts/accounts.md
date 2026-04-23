# Account

An **Account** is the durable loyalty container in Convercus. It anchors balances, bookings, transactions, memberships, identifiers, and account-facing coupon views.

The account is not the personal profile and it is not the balance ledger itself. User data describes a person; bookings record point movements; the account is the object those loyalty concerns attach to.

## Why It Matters

Most loyalty flows start from an account or from one of its identifiers. A checkout, app, or support workflow usually needs an account before it can earn points, spend points, inspect balance, or show account coupons.

The published account lifecycle states are:

- `ACTIVE`
- `INACTIVE`
- `LOCKED`
- `TERMINATED`

## How It Relates To Other Concepts

- **Identifier**: An account-scoped lookup handle such as a card number, barcode, or alias.
- **User**: A separate profile record for a person. An account can exist before a user profile is linked.
- **Membership**: The relationship between a user and an account. It carries account-linked relationship and opt-in state.
- **Transaction**: A commercial event that may be attached to the account.
- **Booking**: The account-side point movement created by loyalty activity.
- **Coupon**: Account-facing coupon views show what this account can see, activate, preview, or redeem.

## In Practice

Use the [Account Service](/guides/usage/capabilities/account-service) when the integration needs to create or read accounts, resolve identifiers, inspect balances, manage memberships, submit account-linked transactions, or show account coupons.

Account-first onboarding is valid for programs that allow anonymous or not-yet-registered loyalty usage. In that model, the account is created first and the user profile or membership is added later.

## Related Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding)
- [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer-at-pos-or-checkout)
- [Account API reference](/account)
