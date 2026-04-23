# Environment and Program Setup

Use this guide for the practical setup work that prepares staging first and production later. It explains what gets prepared in each environment and which setup areas need client-side coordination.

## Staging First

Staging is the working environment for workshops, configuration review, and technical validation. It is where the agreed modules and the first integration paths are exercised before anything moves toward production.

| Environment | Purpose | Content | API Base URL | Auth Model |
| --- | --- | --- | --- | --- |
| Staging | Workshops, integration work, and testing | Test data and validated configuration work | `https://staging.convercus.io` | OAuth 2.0 |
| Production | Live operations | Real data | `https://api.convercus.io` | OAuth 2.0 |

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

- Use [Setup and Configuration](/guides/technical-setup/configuration) for initial access and authentication setup.
- Use [API Authentication](/guides/technical-setup/api-authentication) for OAuth token URLs, bearer tokens, and refresh behavior.
- Use [Program Service](/guides/usage/capabilities/program-service) when you need the detailed program-domain API surface.
- Use [Go-Live](/guides/onboarding/go-live) for the launch sequence and hypercare phase.
