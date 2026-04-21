# Environment and Program Setup

Use this guide for the practical setup work that prepares staging first and production later. It explains what gets prepared in each environment and which setup areas need client-side coordination.

## Staging First

Staging is the working environment for workshops, configuration review, and technical validation. It is where the agreed modules and the first integration paths are exercised before anything moves toward production.

## Main Setup Areas

These are the main setup categories clients usually need to align during this phase:

| Setup Area | What It Covers | Main Owner |
| --- | --- | --- |
| Program baseline | Core loyalty setup, enabled modules, and agreed defaults | 🔵 Convercus |
| Business rules | Earning, tiers, coupon behavior, and validation rules | 🔵 Convercus with 🔴 client input |
| Customer and account settings | Relevant profile, consent, and operational settings | 🔵 Convercus with 🔴 client input |
| Connected systems | POS, webshop, CRM, and other client-side integrations | 🔴 Client |
| Production cutover readiness | Validation that the approved setup is ready to be mirrored live | 🔵 Convercus with 🔴 client approval |

## Production Preparation

Production is prepared once staging has been validated and the project is approaching launch. At that point:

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
- Use [Program Service](/guides/usage/capabilities/program-service) when you need the detailed program-domain API surface.
- Use [Go-Live](/guides/onboarding/go-live) for the launch sequence and hypercare phase.
