# Stores

**Stores** represent physical or digital outlets that belong to a Partner. They provide the structural link between Partners and Interaction Points and are an important element for program reporting, coupon eligibility, and customer-facing features like the Store Finder.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What a Store is and its role in the Convercus data model
* Whether Stores are mandatory or optional
* Dependencies with Partners and Interaction Points
* Which database tables store Store information
* How to manage Stores via the Convercus API

***

## What is a Store?

A **Store** represents a retail location, branch, or digital shop that is part of a Partner structure. Stores can be physical outlets with addresses and GPS coordinates, or online shops. Stores:

* Belong to exactly one **Partner**.
* Can contain multiple **Interaction Points** (cash registers, kiosks, apps, or online shops).
* Appear in the **customer app Store Finder** if address and GPS coordinates are configured.

💡 **Hint**: Stores are **optional** in the program configuration but highly recommended for accurate reporting and store-level campaign targeting.

***

## Dependencies

| Object                | Relationship to Store                                                     | Why it matters                                     |
| --------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- |
| **Partner**           | A Store must belong to exactly one Partner.                               | Provides commercial context.                       |
| **Interaction Point** | Interaction Points can be linked to a Store.                              | Enables register-level or webshop-level reporting. |
| **Transactions**      | Transactions reference Interaction Points, which may be linked to Stores. | Enables store-level KPIs.                          |
| **Coupons**           | Coupons can be restricted to specific Stores.                             | Useful for local promotions.                       |

***

## Lifecycle scenarios

| Action               | Description                       | Impact                                                                               |
| -------------------- | --------------------------------- | ------------------------------------------------------------------------------------ |
| **Create Store**     | Add a new outlet under a Partner. | Store becomes available for reporting and Store Finder.                              |
| **Update Store**     | Change address, GPS, or metadata. | Updates store visibility in Store Finder and reporting.                              |
| **Deactivate Store** | Mark Store as inactive.           | Preserves history but removes from Store Finder and prevents new Interaction Points. |

***

## Database tables

| Table / View          | Purpose                                              | Key fields                                            |
| --------------------- | ---------------------------------------------------- | ----------------------------------------------------- |
| **store**             | Stores outlet definitions.                           | `store_id`, `partner_id`, name, address, GPS, status. |
| **interaction_point** | References a Store (optional).                       | `interaction_id`, `store_id`.                         |
| **transaction**       | Transactions can be linked to store via interaction. | `transaction_id`, `interaction_id`.                   |

***

## Managing Stores via API

Common actions:

* **Create Store** under a Partner
* **Update Store** details
* **Deactivate Store** while preserving history
* **List Stores** for reporting and configuration

👉 See the [API Reference](https://doc.convercus.io/reference) to explore and test all available **Store endpoints**.

***

## Operations & support notes

| Topic                  | Guidance                                                                  |
| ---------------------- | ------------------------------------------------------------------------- |
| **Store Finder**       | Configure address, opening hours, and GPS for visibility in customer app. |
| **Partner assignment** | A Store always belongs to exactly one Partner.                            |
| **Deactivation**       | Inactive Stores remain in history but are hidden from Store Finder.       |
| **Coupon targeting**   | Restrict coupons to Stores for local promotions.                          |

***

## Next steps

Continue to **Interaction Point**, which explains how registers, kiosks, and digital touchpoints are linked to Partners and Stores.
