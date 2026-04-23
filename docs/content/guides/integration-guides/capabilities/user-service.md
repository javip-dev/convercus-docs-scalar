# User Service

The User service manages program-scoped end-user profiles, registration data, credential request flows, custom-property values, and user lifecycle history. Create and profile-update flows should use the newer `/v2/users` routes, while some supporting operations remain under `/users/...`. For the full contract surface, see the [User API reference](/user).

## What This Capability Does

Use the User service to:

- create and maintain a person's profile inside one program
- read registration data and registration completion state
- update user custom-property values
- request password resets or directly change known-user passwords
- resend pending registration notifications
- inspect user lifecycle events for support or audit use cases

## When To Use This Surface

Use this surface when the channel owns profile, registration, credential, or user-audit behavior. If the task is loyalty balance, account identification, account-linked opt-ins, or account transactions, use [Account Service](/guides/usage/capabilities/account-service) as the anchor and link the user through membership.

## Main Objects This Surface Works With

- [User](/guides/key-concepts/users): the program-scoped profile record for a person.
- Registration data: onboarding data and completion state attached to the user.
- Custom properties: program-defined profile attributes.
- User events: lifecycle history for profile, credential, registration, and deletion activity.
- [Membership](/guides/key-concepts/memberships): the account-linked relationship used when user profile state connects to loyalty account state.

## High-Value Workflows

### Create or update a profile

Use `POST /v2/users` for new profiles. Use `PATCH /v2/users/{userId}` when the client is changing only part of the profile, and `PUT /v2/users/{userId}` only when the client intentionally owns the full replacement state.

On profile PATCH, omit `customProperties` to preserve the current array. If `customProperties` is included, send the full desired array.

### Follow registration state

Profile creation and registration completion are separate concerns. Use `GET /v2/users/{userId}/registrationdata` and inspect `completedAt` when the integration needs to know whether onboarding has completed.

### Choose password reset or password change

Use `PATCH /users/{userId}/password` when the target user is known and the integration is changing stored credentials directly. Use `POST /users/password-reset-request` when the flow starts from submitted login or program information.

Password reset requests should be treated as submission flows, not as existence checks.

### Resend registration notification

`POST /users/resend-notification-request` is meaningful for pending registration follow-up, especially `NEW_REGISTRATION`. If the user does not exist or registration is already complete, the flow can still resolve without proving anything to the caller.

### Inspect lifecycle history

Use the user event history when support or audit tooling needs to see profile, credential, registration-data, or deletion activity over time.

## Client-Relevant Caveats

- Every operation in the published contract requires `interaction-id`.
- `emailAddress` is required for create and replace flows.
- Prefer `/v2/users` for create and profile update flows.
- Replace-style updates can clear omitted state. Use them only when the client owns the full current profile.
- Registration completion should be read from registration data and `completedAt`, not inferred from user creation.
- Password reset and resend-notification endpoints are request-submission operations, not reliable existence checks.
- If credentials are changed and then used immediately, allow for short propagation time before treating login as failed.

## Related Guides and References

- [User API reference](/user) for the full endpoint and schema contract
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding) for first-time registration
- [Update Customer Profile and Opt-Ins](/guides/usage/scenarios/update-customer-profile-and-opt-ins) for profile and consent maintenance
- [Update Semantics FAQ](/guides/usage/faqs/update-semantics-faq) for replace-versus-patch caveats
- [Account Service](/guides/usage/capabilities/account-service) for account, membership, balance, and loyalty state
