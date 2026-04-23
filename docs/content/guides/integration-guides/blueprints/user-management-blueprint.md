# User Management Blueprint

Use this blueprint when you need the high-level orchestration for registration, customer identification, profile maintenance, and opt-in management across external channels.

This blueprint links to implementation scenarios; it does not replace them.

## Flow Overview

```mermaid
sequenceDiagram
    participant C as Customer
    participant APP as POS / App / Webshop
    participant A as Account API
    participant U as User API
    participant S as Search API

    C->>APP: Register, identify, or update profile
    APP->>A: Create or resolve account
    APP->>U: Create or update user profile
    APP->>A: Create or update membership and opt-ins
    APP->>S: Search only when identifier-first lookup is not enough
```

## Scenario Map

| Need | Use this scenario | Main surfaces |
| --- | --- | --- |
| New customer enrollment | [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding) | Account API, User API |
| Existing customer lookup at checkout | [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer-at-pos-or-checkout) | Account API, Search API, User API |
| Profile, consent, or opt-in maintenance | [Update Customer Profile and Opt-Ins](/guides/usage/scenarios/update-customer-profile-and-opt-ins) | User API, Account API |

## Orchestration Decisions

- Prefer identifier-first account resolution. Use search as fallback, not as the default path.
- Treat account, user, and membership as separate objects with separate responsibilities.
- Let account-first onboarding exist when the program allows anonymous or not-yet-registered loyalty usage.
- Treat registration completion as separate from simple profile creation when `completedAt` matters.
- Use replace-style profile updates only when the client intentionally owns full object state.
- Treat membership opt-ins and custom-property arrays carefully because some write paths behave like full replacement.

## Business Rules and Failure Modes

- A customer can have an account without a fully registered user profile.
- Membership is the important object for opt-in state in account-linked onboarding.
- Search should usually be filtered to the relevant domain when the goal is loyalty identification.
- Unknown-user password-reset and resend-notification flows should be treated as request-submission behavior, not existence checks.
- Some account and membership reads can lag briefly after writes.

## Related Guides

- [Account](/guides/key-concepts/accounts)
- [User](/guides/key-concepts/users)
- [Membership](/guides/key-concepts/memberships)
- [Identification and Search FAQ](/guides/usage/faqs/identification-and-search-faq)
- [Update Semantics FAQ](/guides/usage/faqs/update-semantics-faq)
