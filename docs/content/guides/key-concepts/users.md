# User

A **User** is the program-scoped profile record for a person. It holds profile and registration-related data, but it is not the loyalty account and does not hold loyalty balance.

User data describes a person. Membership carries account-linked relationship and opt-in state.

## Why It Matters

Use the user concept when an integration needs to create or update profile data, follow registration progress, work with registration data, or inspect user lifecycle history.

The separation between user and account lets programs support account-first onboarding, profile creation later, and profile-specific workflows without making the user record the loyalty container.

## How It Relates To Other Concepts

- **Account**: Holds loyalty state such as balances, transactions, bookings, and coupon visibility.
- **Membership**: Links the user to an account and carries relationship and opt-in state in account context.
- **Registration data**: Stores onboarding data and completion state for the user profile.
- **Lifecycle history**: User events provide audit and support context for profile and registration activity.

## In Practice

Create or update a user when the channel owns profile data for a person in one program. Do not infer loyalty status from the user alone; account and membership state decide whether that person can participate in account-linked loyalty flows.

When registration completion matters, read registration state explicitly instead of treating profile creation as proof that onboarding is finished.

## Related Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Customer Registration and Onboarding](/guides/usage/scenarios/customer-registration-and-onboarding)
- [Update Customer Profile and Opt-Ins](/guides/usage/scenarios/update-customer-profile-and-opt-ins)
- [User API reference](/user)
