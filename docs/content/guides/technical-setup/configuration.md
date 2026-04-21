# Setup and Configuration

This guide is part of the **Getting Started → Onboarding → Technical Setup** journey. It explains how to set up and configure your Convercus environments after the Conception phase. Both project managers and IT specialists will find practical guidance here, whether you are new to loyalty systems or replacing an existing solution.

The setup process includes two major parts:

1. **Environment Setup** – receiving and accessing your staging and production systems.
2. **Configuration & Setup Process** – preparing modules, user management, OAuth connectivity, and executing the initial setup steps.

***

## Summary

After reading this page, you will know:

* How to access and configure your staging and production environments.
* How OAuth authentication works with Convercus as the default IdP (and optional client IdP).
* Which initial configurations are required before integrations can begin.
* Which API endpoints are used for setup and configuration.
* The recommended first-time setup process.

***



## 1. Environment Setup

Convercus provides both **staging** and **production** environments. These environments are the foundation for all workshops, testing, and the final go-live.

**Key facts:**

* 🔴 **Staging Environment** is delivered during the Conception phase, preconfigured with standard modules.
* 🔴 **Production Environment** is prepared closer to go-live, reflecting the validated staging setup.
* 🔴 Default authentication is handled by the **Convercus Identity Provider (IdP)**.
* 🔵 Optionally, clients may integrate their own IdP (SAML / OIDC).



📌 **Legend**

* 🔴 Performed by Convercus
* 🔵 Performed by Client



📘 **Table: Environment Access**

| Environment | URL                                                          | Authentication | Notes                                            |
| ----------- | ------------------------------------------------------------ | -------------- | ------------------------------------------------ |
| Staging     | [https://staging.convercus.io](https://staging.convercus.io) | OAuth 2.0      | Includes test data, used for workshops & testing |
| Production  | [https://api.convercus.io](https://api.convercus.io)         | OAuth 2.0      | Real customer data, live operations              |



***



## 2. Configuration & Setup Process

After environment setup, Convercus and the client jointly complete the configuration and first-time setup process. This includes preparing modules, user access, and testing connections.

### Configuration tasks performed by Convercus

* 🔴 Configure **loyalty program base settings** according to agreed specifications.
* 🔴 Configure **modules** required for project scope (Accounts, Transactions, Coupons, Reporting, etc.).
* 🔴 Invite **Admin users** to the system via the Admin Portal.
* 🔴 Provide staging environment credentials and access details.

Once these steps are complete, Convercus provides access to the Admin Portal for client-side review and testing.

### Configuration and setup tasks performed by the Client

* 🔵 Log in to the Admin Portal and verify configuration.
* 🔵 Test OAuth connection and API access.
* 🔵 Test API connectivity from client systems (POS, online shop, CRM, etc.).
* 🔵 Align with Convercus Project Manager for configuration sign-off.

📊 **Configuration & First-Time Setup Overview**

```mermaid
sequenceDiagram
    participant Client_PM as Client PM / IT
    participant Admin as Admin Portal
    participant OAuth as OAuth Service
    participant API as Convercus APIs

    Client_PM->>Admin: Login with staging credentials
    Admin-->>Client_PM: Access to program settings

    Client_PM->>OAuth: Request OAuth token
    OAuth-->>Client_PM: Return access token

    Client_PM->>Admin: Verify configuration settings
    Client_PM->>API: Test access to endpoints (optional)

    Client_PM->>POS/Shop: Test API connectivity
    POS/Shop-->>Client_PM: Send test results

    Client_PM->>Convercus_PM: Request configuration sign-off
    Convercus_PM-->>Client_PM: Approval and next steps
```

💡 **Guidance:** Adaptations of client-side systems (POS, shop, CRM, email marketing) must be aligned with Convercus configurations.

📌 **Legend**

* 🔴 Performed by Convercus
* 🔵 Performed by Client



***



## 3. API Endpoints for Setup & Configuration

| Area            | Endpoint            | Reference                                                                                                                                  |
| --------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Authentication  | `POST /oauth/token` | <Anchor label="OAuth Authentication" target="_blank" href="https://doc.convercus.io/docs/api-authentication">OAuth Authentication</Anchor> |
| User Management | `POST /users`       | <Anchor label="User Management" target="_blank" href="https://doc.convercus.io/reference/adduserusingv2post#/">User Management</Anchor>    |
| Program Setup   | `POST /programs`    | <Anchor label="Program Setup" target="_blank" href="https://doc.convercus.io/reference/getblacklistitemusingget#/">Program Setup</Anchor>  |

See <Anchor label="API Reference" target="_blank" href="https://doc.convercus.io/reference/getting-started#/">API Reference</Anchor> for all available API-Endpoints.

***

✅ With setup and configuration complete, your environments are ready for **integration and testing**. The next guide will cover **Environment Preparation (Program Setup)**.
