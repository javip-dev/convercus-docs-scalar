# Partner

A **Partner** represents a business entity participating in the Convercus loyalty program. Partners may be retailers, brands, or other organizational units that own or operate **Stores** and channels where loyalty interactions take place. Each Partner can have multiple **Stores** and **Interaction Points** and is responsible for managing the commercial context of loyalty activities.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What a Partner is and how it is used in Convercus
* How Partners, Stores, and Interaction Points relate to each other
* Mandatory vs. optional attributes of a Partner
* Dependencies with Accounts, Transactions, and Coupons
* Lifecycle management of Partners
* Partner-level product catalogs and blacklists
* How the Partner & Store module structures loyalty programs
* Which database tables store Partner information
* How to manage Partners via the Convercus API

***

## What is a Partner?

The module **“Partner & Stores”** manages and configures all Partners and their Stores connected to the loyalty program. It forms the backbone of the program’s structure, ensuring that both **physical and digital points of sale** are seamlessly integrated into the system.

A **Partner** defines the commercial entity (e.g., a retailer, franchise group, or brand) under which Stores and channels operate. Partners group **Interaction Points** and provide a framework for reporting, coupon eligibility, and program rules.

* **Stores** are created inside a Partner to represent physical or digital outlets. Stores are **not mandatory** but recommended for detailed reporting and appear in the **customer app’s store finder**. Depending on configuration, stores may display address, opening hours, phone number, and can be localized via GPS.
* **Interaction Points** can be configured at different levels:
  * **Outside of Partner context** (global Interaction Points)
  * **At Partner level** (Interaction Point linked directly to Partner)
  * **At Store level** (Interaction Point linked to a specific Store. E.g. one per store or one per cash register)
* **Product Catalogs and Blacklists** can be maintained per Partner. Alternatively, catalogs and blacklists can also be managed **globally** and applied across all Partners.

***

## Flexible Partner structures

The Partner structure is highly flexible and supports different models:

* **Network Partner** – a parent organization grouping AFFILIATE partners.
* **Affiliate Partner** – subordinate entities operating under a NETWORK partner.
* **Standard Partner** – a standalone partner not linked to a network.

This flexibility enables the management of complex loyalty programs, such as a holding company with multiple brands, or a single retailer with a wide branch network.

***

## Mandatory vs. optional data

| Field Group             | Mandatory? | Examples / Notes                                                           |
| ----------------------- | ---------- | -------------------------------------------------------------------------- |
| **partner_id**          | Mandatory  | Unique identifier of the Partner.                                          |
| **Name**                | Mandatory  | Business entity name (e.g., “Retailer A”).                                 |
| **Status**              | Mandatory  | ACTIVE / INACTIVE.                                                         |
| **Stores**              | Optional   | Physical or online outlets under the Partner.                              |
| **Catalog / Blacklist** | Optional   | Product catalog and restrictions specific to Partner, or managed globally. |
| **Custom fields**       | Optional   | Program-specific metadata for reporting.                                   |

***

## Dependencies

| Object                          | Relationship to Partner                                                            | Why it matters                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Store**                       | Stores are created under a Partner. Optional but useful for reporting.             | Enables store-level analytics and customer app integration.                       |
| **Interaction Point**           | Can exist outside of Partner, on Partner level, or inside a Store.                 | Provides flexibility for modeling channels.                                       |
| **Transactions**                | Transactions reference Interaction Points, which are linked to Partners or Stores. | Enables reporting and eligibility rules by Partner/Store.                         |
| **Coupons**                     | Coupons can be limited to specific Partners or Stores.                             | Used for targeting campaigns.                                                     |
| **Product Catalog / Blacklist** | Can be managed per Partner or globally.                                            | Determines which products earn points, are eligible for coupons, or are excluded. |
| **Accounts**                    | Accounts do not directly link to Partners but are associated through transactions. | Enables customer activity reporting per Partner.                                  |

***

## Lifecycle scenarios

| Action                         | Description                                                                                    | Impact                                                                               |
| ------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Create Partner**             | Add a new business entity to the program.                                                      | Enables configuration of Stores, Interaction Points, and catalogs.                   |
| **Create Store**               | Add a Store under a Partner (optional). Stores also appear in the customer app’s store finder. | Allows store-level tracking, GPS integration, and coupon eligibility.                |
| **Update Partner**             | Adjust name, status, or metadata.                                                              | Keeps reporting and targeting accurate.                                              |
| **Maintain Catalog/Blacklist** | Define allowed or excluded products at Partner or global level.                                | Controls earn rules, coupon usage, and restrictions.                                 |
| **Deactivate Partner**         | Mark Partner as INACTIVE if no longer active.                                                  | Prevents new Interaction Points or coupons being assigned, while preserving history. |

***

## Database tables

| Table / View            | Purpose                                                                   | Key fields                                          |
| ----------------------- | ------------------------------------------------------------------------- | --------------------------------------------------- |
| **partner**             | Stores Partner definitions.                                               | `partner_id`, name, status.                         |
| **store**               | Optional child entity of Partner representing outlets.                    | `store_id`, `partner_id`, name, status, GPS info.   |
| **interaction_point**   | Interaction Points can reference either a Partner or a Store.             | `interaction_id`, `partner_id`, `store_id`.         |
| **catalog / blacklist** | Defines products included or excluded for a Partner or globally.          | Product codes, restrictions, partner_id (optional). |
| **transaction**         | Transactions link indirectly via interaction_id → partner_id or store_id. | `transaction_id`, `interaction_id`.                 |

***

## Managing Partners via API

Common actions:

* **Create a Partner** with partner_id and business details.
* **Create Stores** under a Partner to represent outlets (shown in customer app).
* **Maintain product catalogs or blacklists** per Partner or globally.
* **Update Partner** metadata (name, status, business unit).
* **List all Partners** and their Stores for reporting and configuration.

👉 See the [API Reference](https://doc.convercus.io/reference) to explore and test all available **Partner endpoints**.

***

## Operations & support notes

| Topic                           | Guidance                                                                                                          |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Partner hierarchy**           | Large programs may structure Partners as networks with affiliate brands or as standard Partners with many Stores. |
| **Interaction Point placement** | Can be defined globally, on Partner level, or on Store level depending on business needs.                         |
| **Product catalogs**            | May be Partner-specific or managed globally across all Partners.                                                  |
| **Blacklists**                  | Can restrict excluded products per Partner or globally.                                                           |
| **Store finder**                | Stores configured under Partners appear in the customer app with details like address, hours, phone, and GPS.     |
| **Deactivation**                | Deactivated Partners remain in history but cannot be assigned new Interaction Points.                             |
| **Coupon targeting**            | Ensure correct Partner/Store assignment for coupons restricted to specific entities.                              |

***

## Analytics & KPIs

Examples of Partner-related KPIs:

* **Transactions per Partner** – volume of purchases per business entity.
* **Transactions per Store** – drilldown into store-level activity.
* **Coupon usage per Partner/Store** – effectiveness of targeted campaigns.
* **Points earned/redeemed per Partner** – loyalty contribution by entity.
* **Product-level KPIs** – track earn/redeem rules by catalog and blacklist.

***

## Next steps

Continue to **Stores**, which explains how physical and digital outlets are structured under Partners and how they connect to Interaction Points and reporting.
