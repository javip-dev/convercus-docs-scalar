# User

A **User** is the program-scoped profile record for a person. It holds profile data and related lifecycle information, but it is not the loyalty balance container.

## Why It Matters

Use the user concept when your integration needs to create or update profile data, follow registration progress, work with registration data, or inspect user lifecycle history.

The user concept is deliberately separate from the loyalty account. That separation lets a program support account-first onboarding, profile creation later, and profile-specific workflows without making the user record itself the loyalty object.

## How It Relates To Other Concepts

- **Account**: The account holds loyalty state such as balances, transactions, and coupon visibility.
- **Membership**: Membership links the user to the account and carries opt-in state in account context.
- **Registration data**: Registration completion should be read from the user-side registration data flow when it matters.
- **Lifecycle history**: User events provide audit and support context for profile and registration activity.

## What Integrators Usually Do With It

- create a program-scoped user profile
- update profile data over time
- read registration data when completion state matters
- inspect user lifecycle events for support or audit use cases
- attach the user to an account through membership

Keep profile and consent concerns separate. User data describes the person; membership is the account-linked relationship object used for opt-ins in loyalty context.

## Related Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding)
- [User API reference](/user)
