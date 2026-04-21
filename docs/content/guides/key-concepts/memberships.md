# Membership

A **Membership** is the relationship between an **Account** and a **User**. It is the object that connects profile identity to account-based loyalty behavior.

## Why It Matters

Membership is the bridge between account-first loyalty flows and person-level profile data. It is also the right concept for account-linked opt-ins and onboarding flows that turn an anonymous account into a registered relationship.

## How It Relates To Other Concepts

- **Account**: The account is the loyalty container that membership attaches the user to.
- **User**: The user is the profile record connected through membership.
- **Opt-ins**: Membership is the account-context relationship object used for opt-in state in the published guides.
- **Registration**: Membership creation is a key step in registration and onboarding flows.

## What Integrators Usually Do With It

- create a membership after creating the account and user
- read memberships in account context
- update opt-in state for an existing membership
- remove a membership when the relationship should no longer exist

Some program models support more than one membership on the same account. Treat that as supported account architecture, not as a reason to assume every program uses shared-account behavior.

## Related Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding)
- [Account API reference](/account)
