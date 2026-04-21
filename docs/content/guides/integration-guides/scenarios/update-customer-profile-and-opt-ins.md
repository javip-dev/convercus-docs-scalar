# Update Customer Profile and Opt-Ins

## What This Scenario Covers

Use this page when a channel needs to change customer profile data, consent state, or other registration-linked details after onboarding.

## When To Use It

Use this scenario when:

- a customer edits profile data in app or webshop
- support staff corrects customer information
- a channel needs to update opt-ins on an existing membership

## Actors and Inputs

- user id and, when relevant, account and membership ids
- updated profile fields
- full opt-in set when the write path expects replacement semantics
- `interaction-id`

## Recommended Flow

```mermaid
flowchart TD
    A[Need to update customer data] --> B{Profile fields or opt-ins?}
    B -->|Profile| C[Choose replace vs partial update intentionally]
    B -->|Opt-ins| D[Read current membership state]
    C --> E[Submit user update]
    D --> F[Submit full opt-in set when required]
    E --> G[Confirm resulting state]
    F --> G
```

## Key Decisions

### When should replace semantics be used?

Use full replace only when the client intentionally owns the full current state. If the UI edits only a subset of fields, a narrower update path is safer.

### Why are opt-in writes special?

Membership-linked opt-in updates are easy to misuse because some flows behave like full replacement rather than additive patching. Treat them as state replacement unless your verified contract says otherwise.

### What about custom properties?

Custom properties are program-defined and should be treated carefully. If the update path expects the full array, send the full current set rather than only the changed entry.

## Failure Modes and Edge Cases

- Replace-style profile updates can clear omitted fields.
- Custom-property arrays may need full-array replacement even in otherwise partial flows.
- Membership opt-in writes may remove unspecified opt-ins if the contract expects the full set.
- Program-specific fields can differ by tenant, so clients should tolerate shape expansion.

## Related Capability Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [User API reference](/user)
- [Account API reference](/account)
