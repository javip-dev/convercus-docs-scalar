# Account Service

The Account service is the account-centric API surface for loyalty accounts, balances, identifiers, memberships, account-linked transactions, and account-facing coupon views. It presents one account product surface to clients even when the underlying data is composed from several domains. For the full contract surface, see the [Account API reference](/account).

## What This Capability Does

Use the Account service to:

- create and read loyalty accounts
- resolve, attach, list, lock, or unlock account identifiers
- inspect point balance, locked balance, currency balance, and account details
- create and maintain memberships in account context
- preview, create, attach, and list account-linked transactions
- read account-facing coupon views and redemption history

## When To Use This Surface

Use this surface when the account is the anchor of the workflow. Typical examples are customer identification, registration flows that create a loyalty container, balance checks before checkout, account-linked transaction submission, membership and opt-in maintenance, and account coupon display.

Do not use this guide for standalone identifier inventory generation or batch export. Those workflows belong to [Account Identifiers](/guides/usage/capabilities/account-identifiers).

## Main Objects This Surface Works With

- [Account](/guides/key-concepts/accounts): the loyalty container that anchors the workflow.
- Identifier: the account-scoped lookup handle used by cards, barcodes, aliases, or similar codes.
- [Membership](/guides/key-concepts/memberships): the account-user relationship and opt-in state.
- [Transaction](/guides/key-concepts/transactions): the commercial activity submitted in account context.
- [Booking](/guides/key-concepts/bookings): the account-side point movement created by loyalty activity.
- [Coupons](/guides/key-concepts/coupons): account coupon views expose coupon-domain behavior in account context.

## High-Value Workflows

### Create and read accounts

Account creation establishes the loyalty container. Clients usually read the base account when they only need lifecycle state, or account details when they need a richer assembled view.

### Resolve and maintain identifiers

Identifier routes are used when an account is known by an external handle. In account context, identifiers support lookup, attachment, replacement, lock, and unlock workflows. Use the separate Account Identifiers guide when the task is batch generation, batch status, or export.

### Inspect balances

Balance routes expose total points, locked points, and currency-converted views derived from the current points state. Treat locked points as temporarily unavailable rather than removed.

### Manage memberships

Membership routes sit under the account surface because the account is normally the anchor for the relationship. Use them for account-linked membership creation, reads, removal, and opt-in updates.

### Submit account-linked transactions

Use account transaction routes when a receipt should affect one known loyalty account. Preview before create when the channel needs confidence about rating or spend behavior before committing the write.

### Read account coupons

Use account coupon views when the integration needs to show what an account can see, activate, preview, redeem, or review without switching to coupon administration flows.

## Client-Relevant Caveats

- The account surface is federated. Some responses are assembled from multiple backing domains, so read-after-write timing can vary by operation.
- Account status matters. Some flows only work for `ACTIVE` or `LOCKED` accounts.
- Membership creation should be treated as eventually consistent. A successful write may not be visible on every read path immediately.
- Transactions and bookings are related but not interchangeable. Transaction writes can later materialize as booking-side account history.
- Currency balance is derived from points and rating configuration. It is not a separate stored currency wallet.
- Account coupons are coupon-domain behavior shown in account context. For coupon lifecycle and rule behavior, see [Coupon Service](/guides/usage/capabilities/coupon-service).

## Related Guides and References

- [Account API reference](/account) for endpoints and schemas
- [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer-at-pos-or-checkout) for account and identifier resolution patterns
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding) for account, user, and membership setup
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) for account-linked purchase flows
- [Pay With Points](/guides/usage/scenarios/pay-with-points) for balance-sensitive spend flows
- [Account Identifiers](/guides/usage/capabilities/account-identifiers) for identifier inventory, batch generation, and batch export workflows
- [User Service](/guides/usage/capabilities/user-service) when the adjacent workflow is user registration or profile management
