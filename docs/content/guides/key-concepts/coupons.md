# Coupons

**Coupons** are promotional instruments in Convercus that grant discounts, extra loyalty points, multipliers, or special rewards. Coupons can be assigned to Accounts, redeemed during transactions, and tracked for reporting and compliance. They are a key mechanism for driving customer engagement and marketing campaigns.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What a Coupon is and how it is used in Convercus
* Mandatory vs. optional attributes of Coupons
* Dependencies with Accounts, Transactions, and Loyalty Points
* Coupon lifecycle from assignment to redemption
* Which database tables store Coupon information
* How to manage Coupons via the Convercus API

***

## What is a Coupon?

A **Coupon** is a loyalty object that modifies program behavior by granting additional benefits such as:

* **Discounts** – percentage or fixed amount reductions on transactions.
* **Extra Points** – additional loyalty points on top of standard earn rules.
* **Multipliers** – boost earn rates (e.g., 2x or 3x points).
* **Rewards** – free products or services.

Coupons can be assigned to **Accounts** and redeemed automatically or manually at **Interaction Points** such as POS, online shops, or apps.

***

## Mandatory vs. optional data

| Field Group          | Mandatory? | Examples / Notes                                                    |
| -------------------- | ---------- | ------------------------------------------------------------------- |
| **coupon_id**        | Mandatory  | Unique identifier of the Coupon.                                    |
| **Name**             | Mandatory  | Display name shown to customers.                                    |
| **Type**             | Mandatory  | Discount, Extra Points, Multiplier, Reward.                         |
| **Validity period**  | Mandatory  | Start/end dates of Coupon validity.                                 |
| **Redemption rules** | Mandatory  | Defines where and how Coupon can be used (Partner, Store, channel). |
| **Status**           | Mandatory  | ACTIVE / INACTIVE / REDEEMED / EXPIRED.                             |
| **Limits**           | Optional   | Max redemptions per account, per day, or total.                     |
| **Custom fields**    | Optional   | Program-specific metadata.                                          |

***

## Dependencies

| Object                | Relationship to Coupon                         | Why it matters                        |
| --------------------- | ---------------------------------------------- | ------------------------------------- |
| **Account**           | Coupons are assigned to Accounts.              | Defines which customers are eligible. |
| **Transactions**      | Coupons are redeemed during transactions.      | Provides the trigger for benefits.    |
| **Loyalty Points**    | Coupons may grant extra points or multipliers. | Drives program incentives.            |
| **Interaction Point** | Determines where Coupons can be redeemed.      | Example: valid only in webshop.       |
| **Partner/Store**     | Coupons may be restricted by Partner or Store. | Enables targeted promotions.          |

***

## Coupon lifecycle

| Stage               | Description                                                   | Impact                                |
| ------------------- | ------------------------------------------------------------- | ------------------------------------- |
| **Create Coupon**   | Defined in the program with rules and benefits.               | Becomes available for assignment.     |
| **Assign Coupon**   | Linked to an Account (manual or automatic).                   | Appears in the Account’s coupon list. |
| **Activate Coupon** | Optional activation step before redemption.                   | Ensures customer intent.              |
| **Redeem Coupon**   | Applied during a transaction at an Interaction Point.         | Triggers discount or extra points.    |
| **Expire Coupon**   | Coupon validity period ends.                                  | No longer usable; remains in history. |
| **Storno/Reverse**  | A redeemed Coupon can be reversed if transaction is refunded. | Adjusts Account balance accordingly.  |

***

## Database tables

| Table / View        | Purpose                                                   | Key fields                                   |
| ------------------- | --------------------------------------------------------- | -------------------------------------------- |
| **account_coupon**  | Tracks assignment of Coupons to Accounts.                 | `coupon_id`, `account_id`, validity, status. |
| **coupon**          | Stores master Coupon definitions.                         | `coupon_id`, name, type, validity, rules.    |
| **account_booking** | Records extra point bookings triggered by Coupons.        | `booking_id`, `coupon_id`, points.           |
| **transaction**     | Holds redemption context when Coupon applied in purchase. | `transaction_id`, `coupon_id`.               |

***

## Managing Coupons via API

Common actions:

* **Create a Coupon** with rules and validity.
* **Assign Coupon** to an Account → [`POST /accounts/{accountId}/coupons`](https://doc.convercus.io/reference)
* **List assigned Coupons** for an Account → [`GET /accounts/{accountId}/coupons`](https://doc.convercus.io/reference)
* **Redeem Coupon** during a transaction → [`POST /transactions`](https://doc.convercus.io/reference)
* **Expire or deactivate Coupon** → [`PATCH /coupons/{couponId}`](https://doc.convercus.io/reference)

All API calls require OAuth authentication.

***

## Example Response – Assigned Coupon

```json
{
  "couponId": "ABC123",
  "name": "Double Points Weekend",
  "type": "MULTIPLIER",
  "status": "ACTIVE",
  "validFrom": "2025-08-01T00:00:00Z",
  "validTo": "2025-08-31T23:59:59Z",
  "redemptionRules": {
    "partnerId": "RetailerA",
    "channel": "POS"
  }
}
```

***

## Operations & support notes

| Topic            | Guidance                                                                         |
| ---------------- | -------------------------------------------------------------------------------- |
| **Assignment**   | Coupons can be assigned automatically (via campaigns) or manually by support.    |
| **Activation**   | Some Coupons require explicit activation by the customer before redemption.      |
| **Restrictions** | Coupons can be limited by Partner, Store, Interaction Point, or product catalog. |
| **Auditability** | Coupon redemption is fully traceable via transactions and bookings.              |
