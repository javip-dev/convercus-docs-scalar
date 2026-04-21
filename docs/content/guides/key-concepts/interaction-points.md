# Interaction Point

An **Interaction Point** represents the technical and business location where loyalty interactions occur in Convercus. Examples include POS cash registers, web shops, apps, or self-service portals. Interaction Points define the **context** for transactions, bookings, and coupon usage, and are essential for traceability, reporting, and eligibility rules.

***

## Summary

After reading this page, you will understand:

* What an Interaction Point is and why it is needed
* Mandatory vs. optional attributes of Interaction Points
* Dependencies with Accounts, Transactions, and Partners
* How Interaction Points are stored in the database
* How to manage Interaction Points via the Convercus API

***

## What is an Interaction Point?

An **Interaction Point** is a configured system or channel that communicates with Convercus APIs. It provides the **interaction_id** header required in most API calls to identify the origin of the request.

Interaction Points are crucial for:

* Tracking where transactions and bookings originate (POS, online shop, app)
* Enforcing business rules and coupon eligibility
* Reporting and analytics (by store, channel, or partner)



## Identifiers & lookup

Each Account can have multiple **Identifiers** of type **APPCODE**, **CARDCODE**, **EXTERNALCODE**, or **ID**. These enable:

* Identifying an Account by scanning a loyalty card or app code at POS/web/app.
* Searching by personal data when the card is not present.
* Resolving an **accountId** from a code using the appropriate `id-type` request header.

> Manage identifier formats and assignment in **Configure environment** and the **API Reference**.

***

## Mandatory vs. optional data

| Field Group        | Mandatory? | Examples / Notes                                                      |
| ------------------ | ---------- | --------------------------------------------------------------------- |
| **interaction_id** | Mandatory  | Unique identifier for the Interaction Point. Used in all API headers. |
| **Name**           | Mandatory  | Human-readable name (e.g., “POS Register #12”).                       |
| **Business unit**  | Mandatory  | Linked partner/store context.                                         |
| **Status**         | Mandatory  | ACTIVE / INACTIVE.                                                    |
| **Type**           | Optional   | POS, webshop, app, kiosk, self-service portal.                        |
| **Custom fields**  | Optional   | Program-specific metadata for reporting.                              |

***

## Dependencies

| Object            | Relationship to Interaction Point                                | Why it matters                              |
| ----------------- | ---------------------------------------------------------------- | ------------------------------------------- |
| **Account**       | Transactions at Interaction Points are linked to Accounts.       | Ensures traceability of loyalty activities. |
| **Transactions**  | Every transaction carries an interaction_id.                     | Defines where the transaction took place.   |
| **Coupons**       | Eligibility rules can depend on Interaction Point type or store. | Example: Coupon valid only in webshop.      |
| **Partner/Store** | Interaction Points are grouped under business units.             | Enables reporting per partner/store.        |

***

## Lifecycle scenarios

| Action                           | Description                                           | Impact                                            |
| -------------------------------- | ----------------------------------------------------- | ------------------------------------------------- |
| **Create Interaction Point**     | New register, webshop, or app channel is configured.  | Enables POS/web/app to send loyalty transactions. |
| **Update Interaction Point**     | Change metadata such as name, type, or business unit. | Keeps reporting accurate.                         |
| **Deactivate Interaction Point** | Marked INACTIVE if system or channel is retired.      | Prevents further transactions from being logged.  |

***

## Database tables

| Table / View          | Purpose                                                       | Key fields                                              |
| --------------------- | ------------------------------------------------------------- | ------------------------------------------------------- |
| **interaction_point** | Stores interaction point definitions.                         | `interaction_id`, name, business_unit_id, type, status. |
| **account_booking**   | References `interaction_id` to trace bookings back to source. | `booking_id`, `interaction_id`.                         |
| **transaction**       | References `interaction_id` to trace transaction origin.      | `transaction_id`, `interaction_id`.                     |

***

## Managing Interaction Points via API

Common actions:

* **Create an Interaction Point** with unique interaction_id.
* **Update Interaction Point** to adjust metadata.
* **List all Interaction Points** for reporting and configuration.

👉 See the [API Reference](https://doc.convercus.io/reference) to explore and test all available **Interaction Point endpoints**.

***

## Operations & support notes

| Topic               | Guidance                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| **Required header** | The `interaction-id` header must always be set; missing or invalid values will cause requests to fail. |
| **Traceability**    | Every booking and transaction record includes the interaction_id for auditing.                         |
| **Deactivation**    | Retired registers or channels should be set to INACTIVE, not deleted, to preserve history.             |

***

## Next steps

Continue to **Transactions** to understand how Coupons interact with purchases and point bookings.
