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

| Concept | Summary |
| --- | --- |
| [Account](/guides/key-concepts/accounts) | The loyalty container used for balances, transactions, memberships, and coupon visibility. |
| [User](/guides/key-concepts/users) | The profile record for a person inside one program. |
| [Membership](/guides/key-concepts/memberships) | The relationship between a user and an account, including opt-ins. |
| [Partner](/guides/key-concepts/partners) | The business structure that organizes participating entities inside a program. |
| [Store](/guides/key-concepts/stores) | An optional outlet under a partner used for more specific reporting and targeting. |
| [Interaction Point](/guides/key-concepts/interaction-points) | The channel or request origin context used by Convercus APIs. |
| [Transaction](/guides/key-concepts/transactions) | A commercial event that can be anonymous or account-linked. |
| [Loyalty Points and Bookings](/guides/key-concepts/bookings) | The balance state and accounting records that reflect loyalty activity. |
| [Coupon](/guides/key-concepts/coupons) | A redeemable offer definition and its account-scoped runtime behavior. |

## Where To Go Next

- Start with [Account](/guides/key-concepts/accounts) if you are designing identification, balance, transaction, or coupon flows.
- Continue with [User](/guides/key-concepts/users) and [Membership](/guides/key-concepts/memberships) for registration and profile modeling.
- Use [Partner](/guides/key-concepts/partners), [Store](/guides/key-concepts/stores), and [Interaction Point](/guides/key-concepts/interaction-points) for channel and business context.
- Use the integration guides under `/guides/usage/...` when you need recommended workflows rather than concept definitions.
