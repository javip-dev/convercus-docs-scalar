# User Management

Use this guide for administrator access in the SelfService Portal. This page is about portal administrators and operational access control, not about customer or end-user APIs.

## Administrator Access Model

Administrators use portal roles to manage the program. One person can hold multiple roles, and role changes usually require a new login before the updated permissions are active.

Machine-to-machine users are separate from portal administrators. They are used for automated API access and do not log in to the SelfService Portal.

## Authentication

OAuth is the standard login model for administrators. Depending on the project setup, authentication can use the Convercus identity provider or an agreed external identity provider. Additional verification such as OTP or other second-factor options may also be enabled.

## Creating and Managing Administrators

Administrator users are managed in the SelfService Portal. They are not created or updated through the customer-facing User Management API.

Typical portal actions include:

- inviting a new administrator
- assigning or changing roles
- limiting access to a specific partner when needed
- locking, unlocking, or deleting an administrator
- triggering password-reset flows for portal users

## Roles

Roles define which parts of the portal an administrator can use. Some roles can be granted across the full program, while others can be limited to one partner context.

| Role | Customers | Coupons | News | Admin Mgmt | Program Settings | Partner Info | Special Rights |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Program Manager | ✔ (all or partner) | ✔ (all or partner) | ✔ (all or partner) | ✔ | ✔ | ✔ | — |
| Operator | ✔ (all or partner) | ✔ (all or partner) | ✔ (all or partner) | ✘ | ✘ | ✔ | — |
| Marketing Manager | View all / edit partner | ✔ (all or partner) | ✔ (all or partner) | ✘ | ✘ | ✘ | — |
| Partner Setting Manager | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ (assigned partner) | — |
| Customer Care Agent | ✔ (all or partner) | ✘ | ✘ | ✘ | ✘ | ✘ | Service only |
| Care Agent (Delete) | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | Delete users |
| Care Agent (Book) | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | Book receipts |
| Care Agent (Write) | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | Lock accounts |
| Care Agent (Read) | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | View only |
| Coupon Approval | ✘ | Approve only | ✘ | ✘ | ✘ | ✘ | Final approval |

## Related Pages

- Use [Setup and Configuration](/guides/technical-setup/configuration) for environment access and initial authentication setup.
- Use [User Service](/guides/usage/capabilities/user-service) when you need customer-profile APIs rather than administrator access.
