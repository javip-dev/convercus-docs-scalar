# Identify a Customer at POS or Checkout

## What This Scenario Covers

Use this page when a store, app, or checkout flow needs to connect a customer action to the correct loyalty account.

The main goal is to choose the fastest reliable identification path:

- identifier-first when the customer presents a card or code
- search as fallback when the customer cannot present an identifier

## When To Use It

Use this scenario when:

- a cashier scans a card or app code
- a webshop has an account identifier available
- a support or store flow needs to recover the loyalty account for a known customer

## Actors and Inputs

- customer-facing channel
- one of:
  - account id
  - card/app/external identifier
  - searchable customer attributes
- `interaction-id`

## Recommended Flow

```mermaid
flowchart TD
    A[Need loyalty identity] --> B{Identifier available?}
    B -->|Yes| C[Resolve account by account id or identifier]
    B -->|No| D[Use search as fallback]
    D --> E[Filter to ACCOUNT when the goal is loyalty identification]
    E --> F[Select matching account]
    C --> G[Read account status]
    F --> G
    G --> H{Need user or consent details?}
    H -->|No| I[Continue transaction flow]
    H -->|Yes| J[Read memberships and user data]
```

Recommended order:

1. Prefer direct account or identifier resolution.
2. Use search only when the customer cannot present the identifier.
3. When searching for a loyalty participant, usually filter to `ACCOUNT` instead of searching every domain.
4. Read memberships and user data only when the channel truly needs them.

## Key Decisions

### Do I need user data to run loyalty flows?

Usually no. Many POS flows only need the loyalty account or identifier. If your channel does not need to display or edit personal data, skip user lookup and keep the checkout path simpler.

### When should search be used?

Use search as fallback, not as the default lookup path. Search is useful when a customer forgot the card or code, but identifier-first flows are cleaner and more deterministic.

### What should be checked after identification?

Check account status before continuing with earn, redemption, or pay-with-points flows. Locked, inactive, or terminated accounts may require a business-side stop even when the identifier resolved correctly.

## Failure Modes and Edge Cases

- Searching across all domains can produce noisy results. Filter to `ACCOUNT` when loyalty identification is the goal.
- Some channels do not need personal data at all. Unnecessary user reads add friction and privacy risk.
- One account can exist without a fully registered user profile.
- Membership data may be absent or incomplete depending on the program's onboarding model.

## Related Capability Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Search Service](/guides/usage/capabilities/search-service)
- [User Service](/guides/usage/capabilities/user-service)

## Related API References

- [Account API reference](/account)
- [Search API reference](/search)
- [User API reference](/user)
