# User Management Blueprint

Use this blueprint when you need the high-level orchestration for registration, profile updates, and customer lookup across external channels.

## Flow Overview

```mermaid
sequenceDiagram
    participant C as Customer
    participant APP as POS / App / Webshop
    participant A as Account API
    participant U as User API
    participant S as Search API

    C->>APP: Start registration or identify self
    APP->>A: Create or resolve account
    APP->>U: Create or update user profile
    APP->>A: Create or update membership
    APP->>S: Search only when identifier is unavailable
```

## Key Decisions

- Prefer identifier-first resolution. Use search as fallback, not as the default path.
- Treat account, user, and membership as separate objects with separate responsibilities.
- Treat registration completion as separate from simple profile creation when `completedAt` matters.
- Use replace-style profile updates only when the client intentionally owns full object state.
- Treat opt-in and custom-property arrays carefully because some write paths behave like full replacement.

## Business Rules and Failure Modes

- A customer can have an account without a fully registered user profile.
- Membership is the important object for opt-in state in account-linked onboarding.
- Search should usually be filtered to `ACCOUNT` when the goal is loyalty identification.
- Unknown-user password-reset and resend-notification flows should be treated as request-submission behavior, not existence checks.

## Integration Notes

- POS usually needs the shortest identification path and often does not need full user data.
- Web and app channels more often own profile edits and registration completion.
- Support tooling often needs user-event visibility in addition to current profile state.

## Related Guides

- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding)
- [Identify a Customer at POS or Checkout](/guides/usage/scenarios/identify-a-customer)
- [Update Customer Profile and Opt-Ins](/guides/usage/scenarios/update-customer-profile-and-opt-ins)
- [Identification and Search FAQ](/guides/usage/faqs/identification-and-search-faq)
- [Update Semantics FAQ](/guides/usage/faqs/update-semantics-faq)
