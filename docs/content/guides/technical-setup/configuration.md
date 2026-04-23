# Setup and Configuration

Use this guide for the first technical setup steps after the project moves from conception into implementation. It covers how access is provided, how authentication is handled, and how the initial technical validation is performed.

## Environment Access

Convercus provides the staging environment first and prepares production later in the project once the validated setup is ready to move toward launch.

| Environment | URL | Purpose | Authentication |
| --- | --- | --- | --- |
| Staging | `https://staging.convercus.io` | Workshops, integration work, and testing | OAuth 2.0 |
| Production | `https://api.convercus.io` | Live operations | OAuth 2.0 |

## Authentication Setup

Default API authentication uses OAuth 2.0 through Convercus Keycloak realms. Integrations call the environment-specific token URL to obtain an access token, then send API requests with:

```http
Authorization: Bearer <access_token>
```

Use [API Authentication](/guides/technical-setup/api-authentication) for token URLs, grant types, refresh behavior, and full request examples.

If agreed for the project, a client-managed identity provider can be integrated for the relevant user-facing or administrator login flows. Machine-to-machine API access still needs the credentials and token flow confirmed during setup.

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

- Use [API Authentication](/guides/technical-setup/api-authentication) for OAuth token requests, bearer tokens, refresh behavior, and legacy login fallback.
- Use [Environment and Program Setup](/guides/technical-setup/environment-and-program-setup) for the staging-to-production preparation flow.
- Use [User Management](/guides/technical-setup/user-management) for administrator creation and role handling in the portal.
- Use [Program Service](/guides/usage/capabilities/program-service) when you need the program-domain API surface rather than setup guidance.
