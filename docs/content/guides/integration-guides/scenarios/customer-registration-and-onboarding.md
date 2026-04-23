# Customer Registration and Onboarding

## What This Scenario Covers

Use this flow when a person is joining the loyalty program for the first time and needs a usable loyalty identity, profile data, and membership connection.

This scenario focuses on the minimum integration story:

- create an account that can earn and redeem
- create or capture the user's profile
- connect both through membership
- treat registration completion separately from simple profile creation

## When To Use It

Use this scenario when:

- a cashier or client application is registering a new customer
- a webshop or app is completing loyalty enrollment
- an anonymous loyalty account needs to become a registered customer

Do not use this page as a field-by-field request reference. For payload shape and schemas, use the [User API reference](/user) and [Account API reference](/account).

## Actors and Inputs

- customer-facing channel such as POS, webshop, or mobile app
- bearer-authenticated Convercus client
- `interaction-id` for every request
- required customer identity and consent inputs for the program

The three objects that matter are:

- `Account`: the loyalty container used for balances, transactions, and coupons
- `User`: the profile record inside one program
- `Membership`: the object that links user and account and carries opt-in state

## Recommended Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant APP as Client App / POS
    participant A as Account API
    participant U as User API

    C->>APP: Start registration
    APP->>A: Create account
    A-->>APP: accountId
    APP->>U: Create user profile
    U-->>APP: userId
    APP->>A: Create membership for accountId + userId
    A-->>APP: membership created
    APP->>U: Read registration data when completion state matters
    U-->>APP: completedAt / registration state
```

Recommended order:

1. Create the account first.
2. Create the user profile in the correct program context.
3. Create the membership that links the user to the account.
4. If the flow depends on registration completion, read registration data and inspect `completedAt`.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Create the loyalty container | `POST /v2/accounts` | Program and interaction context; initial account state when the program controls it. |
| 2 | Create the profile | `POST /v2/users` | `interaction-id`, `emailAddress`, program-scoped profile fields. |
| 3 | Link profile to account | `POST /accounts/{accountId}/memberships` | `accountId`, `userId`, relationship data, opt-in state. |
| 4 | Check registration completion | `GET /v2/users/{userId}/registrationdata` | Inspect `completedAt` when the flow needs a completed-registration signal. |

## Key Decisions

### Should every new member have a user profile immediately?

Not always. Some programs let you start from an account and attach the user later. If the program allows anonymous earning first and registration later, design for account-first onboarding.

### Where should consent and opt-ins live?

Treat membership as the source of account-linked opt-in state. Profile data and consent data are related but not interchangeable.

### What means "registration complete"?

Do not infer completion from account creation or user creation alone. When the flow depends on whether onboarding is truly finished, inspect registration-data state and `completedAt`.

## Failure Modes and Edge Cases

- Creating a user profile does not automatically mean registration is complete.
- Password reset and resend-notification flows are request-submission actions, not reliable existence checks.
- If profile data is updated with replace-style semantics, omitted fields may be cleared.
- Membership updates that change opt-ins should be treated carefully because some flows expect the full opt-in set on write.
- Custom properties are program-defined. Different programs may expose different profile fields over time.

## Related Capability Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [User API reference](/user)
- [Account API reference](/account)
