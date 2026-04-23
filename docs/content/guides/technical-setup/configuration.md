# Setup and Configuration

Use this guide for the technical setup work needed before integration and launch. It covers environment access, setup responsibilities, first validation, and the staging-to-production preparation flow.

Detailed OAuth token URLs, grant types, refresh behavior, request examples, and legacy login details are covered separately in [API Authentication](/guides/technical-setup/api-authentication).

## Environment Access

Convercus provides the staging environment first and prepares production later in the project once the validated setup is ready to move toward launch.

| Environment | Purpose | Content | API Base URL | Auth Model |
| --- | --- | --- | --- | --- |
| Staging | Workshops, integration work, and testing | Test data and validated configuration work | `https://staging.convercus.io` | OAuth 2.0 |
| Production | Live operations | Real data | `https://api.convercus.io` | OAuth 2.0 |

## Authentication Boundary

Default API authentication uses OAuth 2.0 through Convercus Keycloak realms. Integrations call the environment-specific token URL to obtain an access token, then send API requests with:

```http
Authorization: Bearer <access_token>
```

Use [API Authentication](/guides/technical-setup/api-authentication) for token URLs, grant types, refresh behavior, and full request examples.

If agreed for the project, a client-managed identity provider can be integrated for the relevant user-facing or administrator login flows. Machine-to-machine API access still needs the credentials and token flow confirmed during setup.

## Main Setup Areas

These are the main setup categories clients usually need to align during this phase:

| Setup Area | What It Covers | Main Owner | Related Reference |
| --- | --- | --- | --- |
| Program baseline | Core loyalty setup, enabled modules, partners, stores, and agreed defaults | 🔵 Convercus | [Programs API](/programs) |
| Points collection rules | Rules for earning points by receipt, product, campaign, partner, or other agreed criteria | 🔵 Convercus with 🔴 client input | [Transaction API](/transaction) |
| Tier levels | Status levels, thresholds, and benefits such as bronze, silver, gold, or custom levels | 🔵 Convercus with 🔴 client input | [Programs API](/programs) |
| Coupons and rewards | Coupon definitions, account-coupon behavior, promo codes, rewards, and campaign constraints | 🔵 Convercus with 🔴 client input | [Coupon API](/coupon) |
| Transaction validation | Receipt eligibility, exclusions, no-earn behavior, return handling, and validation rules | 🔵 Convercus with 🔴 client input | [Transaction API](/transaction) |
| Account settings | Profile, consent, membership, account, and operational customer settings | 🔵 Convercus with 🔴 client input | [User API](/user), [Account API](/account) |
| Expiration rules | Expiry behavior for points, coupons, rewards, and tier status where applicable | 🔵 Convercus | [Programs API](/programs), [Coupon API](/coupon) |
| Communication settings | Webhook, notification, and external communication integration settings | 🔵 Convercus with 🔴 client input | [Webhooks API](/webhooks) |
| Reporting and dashboards | KPI, dashboard, and reporting setup used to monitor the program after launch | 🔵 Convercus with 🔴 client input | [Reporting API](/report) |
| Connected systems | POS, webshop, CRM, and other client-side integrations that call Convercus APIs | 🔴 Client | [API Authentication](/guides/technical-setup/api-authentication) |
| Production cutover readiness | Validation that the approved staging setup is ready to be mirrored live | 🔵 Convercus with 🔴 client approval | [Go-Live](/guides/onboarding/go-live) |

## First Technical Validation

The initial validation usually covers these activities:

- 🔵 Convercus provides the environment, credentials, and agreed module setup
- 🔵 Convercus enables the client team to start testing against staging
- 🔴 Client teams verify portal access and OAuth connectivity
- 🔴 Client systems test connectivity to the relevant APIs against staging
- 🔴 Both sides align on any setup gaps before broader integration or production preparation continues

## Production Preparation

Production is prepared once staging has been validated and the project is approaching launch. The production configuration should mirror the validated staging setup unless a specific launch difference has been agreed. At that point:

- 🔵 Convercus prepares the live environment based on the validated setup
- 🔴 The client points connected systems to the live endpoints at the agreed cutover time
- 🔵 and 🔴 Both sides confirm that the approved configuration and launch sequence are ready

## Workflow

```mermaid
flowchart TD
    A[Receive staging access] --> B[Review setup and rules]
    B --> C[Connect client systems to staging]
    C --> D[Validate the agreed configuration]
    D --> E[Prepare production environment]
    E --> F[Switch connected systems at cutover]
```

## Related Pages

- Use [API Authentication](/guides/technical-setup/api-authentication) for OAuth token requests, bearer tokens, refresh behavior, and legacy login fallback.
- Use [User Management](/guides/technical-setup/user-management) for administrator creation and role handling in the portal.
- Use [Program Service](/guides/usage/capabilities/program-service) when you need the program-domain API surface rather than setup guidance.
- Use [Go-Live](/guides/onboarding/go-live) for the launch sequence and hypercare phase.
