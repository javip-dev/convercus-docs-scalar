# Introduction to Key Concepts

Use this section to understand how the main Convercus concepts fit together before diving into capability guides or API details.

## High-Level Model

At the center of most loyalty flows is the **Account**. It is the durable loyalty container used for balances, transactions, bookings, memberships, and account-facing coupon views.

Around the account, the model separates identity, profile, commercial activity, and business context:

- **Identifier**: an account-scoped lookup handle such as a card code, app code, external code, or account ID.
- **User**: the program-scoped profile record for a person.
- **Membership**: the relationship between a user and an account, including opt-in state.
- **Transaction**: a commercial event such as a purchase or pay-with-points flow.
- **Booking**: the accounting effect of loyalty activity on an account balance.
- **Coupon**: an offer definition and its account-scoped redemption behavior.
- **Partner / Store / Interaction Point**: the business and channel context in which loyalty activity happens.

```mermaid
erDiagram
    ACCOUNT ||--o{ IDENTIFIER : resolved_by
    ACCOUNT ||--o{ MEMBERSHIP : linked_to
    USER ||--o{ MEMBERSHIP : connected_by
    ACCOUNT ||--o{ TRANSACTION : used_in
    ACCOUNT ||--o{ BOOKING : affected_by
    TRANSACTION ||--o{ BOOKING : can_create
    ACCOUNT ||--o{ ACCOUNT_COUPON : can_view
    COUPON ||--o{ ACCOUNT_COUPON : becomes
    PARTNER ||--o{ STORE : contains
    PARTNER ||--o{ INTERACTION_POINT : scopes
    STORE ||--o{ INTERACTION_POINT : scopes
    INTERACTION_POINT ||--o{ TRANSACTION : originates
```

## Key Concepts At A Glance

<Cards columns={3}>
  <Card title="Account" href="/guides/key-concepts/accounts" icon="fa-regular fa-house">
    The loyalty container used for balances, transactions, memberships, and coupon visibility.
  </Card>

  <Card title="User" href="/guides/key-concepts/users" icon="fa-solid fa-user">
    The profile record for a person inside one program.
  </Card>

  <Card title="Membership" href="/guides/key-concepts/memberships" icon="fa-solid fa-arrows-left-right">
    The relationship between a user and an account, including opt-ins.
  </Card>
</Cards>

<Cards columns={3}>
  <Card title="Partner" href="/guides/key-concepts/partners" icon="fa-solid fa-sitemap">
    The business structure that organizes participating entities inside a program.
  </Card>

  <Card title="Store" href="/guides/key-concepts/stores" icon="fa-solid fa-store">
    An optional outlet under a partner used for more specific reporting and targeting.
  </Card>

  <Card title="Interaction Point" href="/guides/key-concepts/interaction-points" icon="fa-solid fa-cash-register">
    The channel or request origin context used by Convercus APIs.
  </Card>
</Cards>

<Cards columns={3}>
  <Card title="Transaction" href="/guides/key-concepts/transactions" icon="fa-solid fa-cart-shopping">
    A commercial event that can be anonymous or account-linked.
  </Card>

  <Card title="Loyalty Points and Bookings" href="/guides/key-concepts/bookings" icon="fa-solid fa-piggy-bank">
    The balance state and accounting records that reflect loyalty activity.
  </Card>

  <Card title="Coupon" href="/guides/key-concepts/coupons" icon="fa-solid fa-gift">
    A redeemable offer definition and its account-scoped runtime behavior.
  </Card>
</Cards>

## Where To Go Next

- Start with [Account](/guides/key-concepts/accounts) if you are designing identification, balance, transaction, or coupon flows.
- Continue with [User](/guides/key-concepts/users) and [Membership](/guides/key-concepts/memberships) for registration and profile modeling.
- Use [Partner](/guides/key-concepts/partners), [Store](/guides/key-concepts/stores), and [Interaction Point](/guides/key-concepts/interaction-points) for channel and business context.
- Use the integration guides under `/guides/usage/...` when you need recommended workflows rather than concept definitions.
