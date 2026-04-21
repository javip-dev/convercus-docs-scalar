# Users

The User service manages program-scoped end-user profiles, registration data, credential-related request flows, custom-property values, and user lifecycle history. Create and profile-update flows use the newer `/v2/users` routes, while several supporting operations remain under `/users/...`. For the full contract surface, see the [User API reference](/user).

---

## What This Capability Does

Use the User service when you need to work with:

- a person's profile inside one program
- registration-state data attached to that profile
- password-change and password-reset request flows
- registration-notification resend flows
- user-level custom-property values
- user lifecycle history for audit or support

## Where Users Fit

The user record is the profile anchor for one person inside one program. It is not the same thing as membership or account state, but those adjacent domains use the same person context when onboarding continues past profile creation. Registration data matters before or during completion of that onboarding path, while lifecycle events and event history matter later for audit, troubleshooting, and support.

```mermaid
flowchart LR
    P[Person in a program] --> U[User profile]
    U --> R[Registration data]
    U --> A[Account and membership flows]
    U --> E[Lifecycle history]
    R --> N[Pending registration notification resend]
    A --> C[Registration completion becomes visible via completedAt]
    E --> S[Support and audit use cases]
```

## Key Concepts

### Program-scoped user

A user belongs to one program context. Treat the profile as program-scoped rather than globally unique.

### Registration data

Registration data is separate from the base profile. It stores onboarding-related key-value information and later carries completion state through `completedAt`.

This distinction matters because:

- profile creation and registration completion are not the same moment
- resend-notification behavior depends on pending registration state
- completion should be read from registration data, not inferred from create success

### User events

The event-history endpoint exposes user lifecycle activity such as profile changes, credential events, registration-data events, and deletion. Use it when you need audit-style visibility into what happened to a user over time.

### Custom properties

Custom properties are program-defined values attached to the user profile. They matter when your integration has profile attributes that are not part of the fixed base schema.

## High-Value Workflows

### Follow registration state

User creation can include registration data, but that does not mean registration is already complete. If your integration needs to know whether onboarding has moved past the pending state, read `GET /v2/users/{userId}/registrationdata` and inspect `completedAt`.

### Password reset versus password change

Use `PATCH /users/{userId}/password` when you already know the target `userId` and want to change stored credentials directly. Use `POST /users/password-reset-request` when the flow starts from `login` plus `program`.

The reset-request endpoint should be treated as a submission flow, not as an existence check. In implementation, unknown users still resolve without exposing a not-found outcome.

### Resend registration notification

`POST /users/resend-notification-request` is narrower than its name suggests. It currently supports `NEW_REGISTRATION` and is effectively a pending-registration follow-up flow.

In implementation, the request only emits when the user exists and still has pending registration data. If the user does not exist or the registration is already complete, the call still resolves quietly.

### Inspect lifecycle history

Use `GET /events/users/{userId}` when you need a lightweight event timeline for audit, troubleshooting, or support tooling.

## Constraints and Integration Caveats

- Every operation in the published contract requires `interaction-id`.
- `emailAddress` is required for create and replace flows.
- Password-reset and resend-notification endpoints should be treated as request-submission operations, not as proof that a user exists.
- Resend-notification is meaningful only for users with pending registration data.
- Registration completion should be read from registration-data state and `completedAt`, not inferred from create success.
- If you create or change credentials and then authenticate immediately, allow for short propagation time before treating login as failed.

## Related Reference

- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding) for the end-to-end registration flow
- [Update Customer Profile and Opt-Ins](/guides/usage/scenarios/update-customer-profile-and-opt-ins) for ongoing maintenance flows
- [Update Semantics FAQ](/guides/usage/faqs/update-semantics-faq) for replace-versus-patch caveats
- [User API reference](/user) for the full endpoint and schema contract
- [Account Service](/guides/usage/capabilities/account-service) if the next step after profile creation is linking that person to account and membership flows
