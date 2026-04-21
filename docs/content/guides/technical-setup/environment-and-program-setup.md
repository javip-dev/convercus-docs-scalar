# Environment Preparation (Program Setup)

This guide explains how to prepare both staging and production environments for your loyalty program after initial setup. Staging is primarily used for workshops and testing, while production mirrors the validated configuration for go-live.

***

## Summary

After reading this page, you will know:

* How staging and production environments are used in the project.
* Which program setup tasks are required in this phase.
* The details of program rules and settings, and who is responsible for managing them.
* How client IT systems connect to staging and later production.
* The approval and replication process for production readiness.

***

## 1. Staging Environment Preparation

* 🔵 Delivered with preconfigured base modules (Accounts, Coupons, Transactions, Reporting).
* 🔵 Includes training on the **Admin Portal** and **OAuth API connection**.
* 🔵 Used for workshops (functional and technical).
* 🔴 Requires client IT participation to connect POS/CRM/Shop systems.

📌 **Legend**

* 🔵 Convercus or joint configuration
* 🔴 Client-side responsibility

***

## 2. Program Setup Tasks

Program setup ensures that the loyalty program is correctly defined before production. During workshops, these settings are aligned with client business needs. Below is an overview of typical rules and whether they are managed by the client (via **Admin Portal**) or by Convercus (via **backend configuration**).

### Loyalty Program Rules and Settings

| Program Rule / Setting       | Description                                                                 | Managed via Admin Portal (Client) | Managed via Backend (Convercus) | API Reference                                                  |
| ---------------------------- | --------------------------------------------------------------------------- | --------------------------------- | ------------------------------- | -------------------------------------------------------------- |
| **Points Collection Rules**  | Define how members earn points (e.g., per € spent, per product, campaigns). | ✅ Yes                             | 🔵 Optional advanced logic      | [Transactions / Earning](https://doc.convercus.io/reference/)  |
| **Tier Levels**              | Bronze, Silver, Gold, or custom tiers with thresholds and benefits.         | ✅ Yes                             | 🔵 Optional adjustments         | [Program / Configuration](https://doc.convercus.io/reference/) |
| **Coupons & Rewards**        | Rules for issuing coupons, vouchers, and personalized offers.               | ✅ Yes                             | 🔵 Complex campaigns            | [Coupons API](https://doc.convercus.io/reference/)             |
| **Transaction Validation**   | Rules for eligible transactions, exclusions (e.g., discounted items).       | ✅ Yes (product exclusions)        | ✅ Yes                           | [Transactions API](https://doc.convercus.io/reference/)        |
| **Account Settings**         | Member profile fields, opt-ins, GDPR compliance options.                    | ✅ Yes                             | 🔵 Backend enforcement          | [User Management](https://doc.convercus.io/reference/)         |
| **Expiration Rules**         | Expiration of points, coupons, or membership tiers.                         | ❌ No                              | ✅ Yes                           | [Program / Configuration](https://doc.convercus.io/reference/) |
| **Communication Settings**   | Email/SMS notification templates and triggers.                              | ✅ Yes (if integrated)             | 🔵 Backend triggers             | [Integrations / Webhooks](https://doc.convercus.io/reference/) |
| **Reporting and Dashboards** | Setup of KPIs and dashboards for monitoring.                                | ✅ Yes                             | 🔵 Advanced reporting logic     | [Analytics / Reporting](https://doc.convercus.io/reference/)   |

📌 **Legend**

* ✅ Yes → Managed by client in Admin Portal
* ❌ No → Not available in Admin Portal
* 🔵 Backend → Managed by Convercus support team

**Additional Notes:**

* 🔵 Each configuration requires close coordination between Convercus and client IT.
* 🔴 Client adaptations (POS, CRM, online shop, marketing tools) must align with program rules.

***

## 3. Production Environment Preparation

* 🔵 Provisioned closer to go-live.
* 🔵 Mirrors validated staging setup.
* 🔵 Final data and configuration are migrated.
* 🔴 Client systems must be pointed to production endpoints.
* 🔵 Convercus PM coordinates approval.

📊 **Table: Environment Purposes**

| Environment | Purpose            | Content   | Access                                           |
| ----------- | ------------------ | --------- | ------------------------------------------------ |
| Staging     | Workshops, testing | Test data | OAuth 2.0 (Convercus IdP default)                |
| Production  | Go-live operations | Real data | OAuth 2.0 (Convercus IdP or optional client IdP) |

***

## 4. Environment Preparation Workflow

```mermaid
graph TD
    A[Receive staging credentials] --> B[Workshops: define program rules and modules]
    B --> C[Configure staging modules]
    C --> D[Connect client systems to staging APIs]
    D --> E[Validate scenarios with Convercus PM]
    E --> F[Prepare production environment]
    F --> G[Migrate validated configuration]
    G --> H[Redirect client systems to production APIs]
    H --> I[PM sign-off for go-live readiness]

    %% Styling
    style A fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#090685,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#092BFD,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style H fill:#090685,stroke:#333,stroke-width:2px,color:#fff
    style I fill:#092BFD,stroke:#333,stroke-width:2px,color:#fff
```

📌 **Legend**

```mermaid
graph TD
    L1[Convercus/joint configuration]
    L2[Client IT responsibility]
    L3[Milestones & approvals]

    style L1 fill:#00B4D8,stroke:#333,stroke-width:2px,color:#fff
    style L2 fill:#090685,stroke:#333,stroke-width:2px,color:#fff
    style L3 fill:#092BFD,stroke:#333,stroke-width:2px,color:#fff
```

***

✅ With environment preparation complete, the project is ready for **Integration and Testing**.
