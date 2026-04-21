# Account Service

The Account service is the account-centric API surface for loyalty balances, identifiers, memberships, transactions, and coupon views. It looks like one product surface to the client, but it is composed across several backing domains. For the full contract surface, see the [Account API reference](/account).

## What This Capability Does

Use the Account service when you need to:

- create and read loyalty accounts
- resolve accounts through identifiers
- inspect balances, bookings, and enriched account details
- manage memberships in account context
- preview, create, and search account-linked transactions
- work with account-facing coupon and redemption views

## Key Concepts

### Account

The account is the durable loyalty container. It is the stable identity used by surrounding services to attach balances, identifiers, transactions, memberships, and coupons.

Its main lifecycle states are:

- `ACTIVE`
- `LOCKED`
- `INACTIVE`
- `TERMINATED`

### Account details

The details response is the enriched account view. Use it when you need more than the base account record and want the current account context assembled into one response.

### Identifier

Identifiers are external handles such as card numbers, barcodes, or aliases that resolve an account. In the account surface, the identifier story is account-scoped: resolving an account, attaching identifiers to an account, and working through account workflows that start from that identifier.

Bulk identifier generation, batch polling, and identifier export are documented separately under [Account Identifiers](/usage/account-identifiers).

### Balance and reservation state

The balance view includes total points and currently locked points. Locked points are points reserved for an in-flight operation and therefore not fully spendable at that moment.

### Membership

Membership links a user to an account. The account surface exposes these operations because they are usually performed in account context.

### Account transaction

Account transactions are commercial operations attached to an account. They are related to bookings, but they are not the same thing.

### Account coupon

Account coupons are the coupon-domain view of what an account can currently see, activate, preview, or redeem.

## Common Workflows

### Create an account and read it back

Account creation establishes the loyalty container. After that, clients typically read either:

- the base account when they only need core state
- the details view when they need the richer account context in one response

### Resolve or attach identifiers

Use identifiers when the account is known by a card, code, or similar external handle. Identifier operations are often part of onboarding, replacement, and account-lookup flows.

If the task is generating pools of identifiers, monitoring batch progress, or exporting generated codes, use [Account Identifiers](/usage/account-identifiers) and the [Account Identifiers API reference](/account-identifiers) instead of the broader account guide.

### Inspect balances and reservation-sensitive state

Use the balance endpoints when you need:

- current points
- currently locked points
- currency-converted views derived from the points state

Treat locked points as temporarily unavailable rather than deleted or lost.

### Work with memberships in account context

Membership operations are grouped under the account surface because the account is usually the anchor for the relationship. This is the right surface for create, read, update, and delete membership flows tied to one account.

### Preview, create, and search account transactions

Transactions can be previewed before committing. Once booked, they become part of the wider account activity story, but that does not mean every transaction is immediately visible everywhere at the same time.

### Read account coupons and redemption history

Use the account-facing coupon views when the integration needs to show what this account can redeem, inspect coupon state, or review coupon redemptions without switching to coupon-catalog administration flows.

## Client-Relevant Caveats and Constraints

- The account surface is federated. Some responses are composed from multiple backing domains, so read-after-write timing can vary by operation.
- Account status matters. Some flows only work for `ACTIVE` or `LOCKED` accounts.
- Membership creation should be treated as eventually consistent. A successful write request may not mean the resulting membership is immediately visible on the next read.
- Transactions and bookings are related but not interchangeable. Transaction writes can later materialize as booking-side account history.
- Currency balance is derived from the current points state and rating configuration. It should not be treated as a separate stored currency wallet.
- Account coupons are coupon-domain behavior shown in account context. For coupon lifecycle and rule behavior, see [Coupon Service](/usage/coupon-service).

## Related Reference and Next Steps

- [Account API reference](/account) for endpoints and schemas
- [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer) for account and identifier resolution patterns
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions) for account-linked purchase flows
- [Pay With Points](/guides/usage/scenarios/pay-with-points) for balance-sensitive spend flows
- [Account Identifiers](/guides/usage/capabilities/account-identifiers) for identifier inventory, batch generation, and batch export workflows
- [Account Identifiers API reference](/account-identifiers) for standalone identifier-management endpoints
- [Coupon Service](/guides/usage/capabilities/coupon-service) for coupon and account-coupon behavior
- [User Service](/guides/usage/capabilities/user-service) when the adjacent workflow is user registration or profile management
