# Update Customer Profile and Opt-Ins

## What This Scenario Covers

Use this page when a channel needs to change customer profile data, consent state, membership opt-ins, or other registration-linked details after onboarding.

Profile data and opt-ins are related in the customer experience, but they are not the same API concern. Profile fields belong to the user surface; account-linked opt-ins belong to membership state in account context.

## When To Use It

Use this scenario when:

- a customer edits profile data in app or webshop
- support staff corrects customer information
- a channel needs to update opt-ins on an existing membership
- the integration must decide between partial update and full replacement behavior

## Actors and Inputs

- user id
- account id and membership id when opt-ins are changing
- changed profile fields
- full opt-in set when the write path expects replacement semantics
- `interaction-id`

## Recommended Flow

```mermaid
flowchart TD
    A[Need to update customer data] --> B{Profile fields or opt-ins?}
    B -->|Profile| C{Partial change or full replacement?}
    C -->|Partial| D[Patch user]
    C -->|Full replacement| E[Replace user]
    B -->|Opt-ins| F[Read current membership state]
    F --> G[Submit opt-in update]
    D --> H[Confirm resulting state]
    E --> H
    G --> H
```

Recommended order:

1. Decide whether the change belongs to user profile state or membership opt-in state.
2. Use partial profile update when the client only owns changed fields.
3. Use full replacement only when the client owns the full profile state.
4. Read current membership state before changing opt-ins when the client needs to preserve existing choices.
5. Confirm the resulting state when the UI or downstream process depends on it.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Partially update profile fields | `PATCH /v2/users/{userId}` | `interaction-id`, changed profile fields. Omit `customProperties` to preserve them; if included, send the full desired array. |
| 2 | Replace the full profile | `PUT /v2/users/{userId}` | `interaction-id`, `emailAddress`, all fields the client intends to preserve. |
| 3 | Read registration completion | `GET /v2/users/{userId}/registrationdata` | Inspect `completedAt` when completion state matters after profile changes. |
| 4 | Read membership before opt-in change | `GET /accounts/{accountId}/memberships/{membershipId}` | `accountId`, `membershipId`; use the current opt-in set to avoid accidental removal. |
| 5 | Update membership opt-ins | `PATCH /v2/accounts/{accountId}/memberships/{membershipId}` | Opt-in fields only; treat omitted opt-ins according to the API contract. |

## Key Decisions

### When should replace semantics be used?

Use full replace only when the client intentionally owns the full current state. If the UI edits only a subset of fields, a narrower update path is safer.

### Why are opt-in writes special?

Membership-linked opt-in updates are easy to misuse because some flows behave like full replacement rather than additive patching. Treat them as state replacement unless the verified contract says otherwise.

### What about custom properties?

For `PATCH /v2/users/{userId}`, `customProperties` is not merged entry by entry. Omit the field to keep the current array. If you include it, send the complete desired array; anything missing from that array is removed from the user profile.

When changing one custom property through profile PATCH:

1. Read the current user.
2. Merge the custom-property change into the current `customProperties` array.
3. Submit the complete resulting `customProperties` array.
4. Confirm the returned or subsequent user state.

## Failure Modes and Edge Cases

- Replace-style profile updates can clear omitted fields.
- User profile PATCH replaces `customProperties` as a full array when the field is present.
- Membership opt-in writes may remove unspecified opt-ins if the contract expects the full set.
- Program-specific fields can differ by tenant, so clients should tolerate shape expansion.

## Related Capability Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [User API reference](/user)
- [Account API reference](/account)
