# Setup and Configuration

Use this guide for the first technical setup steps after the project moves from conception into implementation. It covers how access is provided, how authentication is handled, and how the initial technical validation is performed.

## Environment Access

Convercus provides the staging environment first and prepares production later in the project once the validated setup is ready to move toward launch.

| Environment | Purpose | Authentication |
| --- | --- | --- |
| Staging | Workshops, integration work, and testing | OAuth 2.0 |
| Production | Live operations | OAuth 2.0 |

## Authentication Setup

The default setup uses the Convercus identity provider. If agreed for the project, a client-managed identity provider can be integrated instead.

At this stage, the main technical goal is to confirm that the client team can:

- access the provided environment
- obtain and use OAuth credentials
- connect the relevant client systems to the exposed APIs

## First Technical Validation

The initial validation usually covers these activities:

- 🔵 Convercus provides the environment, credentials, and agreed module setup
- 🔵 Convercus enables the client team to start testing against staging
- 🔴 Client teams verify portal access and OAuth connectivity
- 🔴 Client systems test connectivity to the relevant APIs
- 🔴 Both sides align on any setup gaps before broader integration work continues

## Related Pages

- Use [Environment and Program Setup](/guides/technical-setup/environment-and-program-setup) for the staging-to-production preparation flow.
- Use [User Management](/guides/technical-setup/user-management) for administrator creation and role handling in the portal.
- Use [Program Service](/guides/usage/capabilities/program-service) when you need the program-domain API surface rather than setup guidance.
