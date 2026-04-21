# Bookings (Loyalty Points)

**Loyalty Points** are the currency of the Convercus loyalty program. They are collected through transactions, bonuses, and promotions and can be redeemed for rewards or as a payment method (PayWithPoints). Loyalty Points are always linked to an **Account** and managed through **Bookings** that reflect earn and burn activity.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What Loyalty Points are and how they are stored
* The difference between available, locked, and total points
* How points are earned, redeemed, or adjusted
* Dependencies with Accounts, Transactions, Coupons, and Bookings
* Which database tables store Loyalty Point information
* How to manage Loyalty Points via the Convercus API

***

## What are Loyalty Points?

Loyalty Points are one of the reward mechanisms in the program. They are stored at the **Account** level (not user or membership). Points are created or consumed through **Bookings**, which are triggered by **Transactions**, **Coupons**, or manual adjustments (_Goodwill Bookings_).

Points can be categorized as:

* **Available points** – can be redeemed immediately.
* **Locked points** – temporarily unavailable until a validity date (e.g., refund periods, fraud checks).
* **Total points** – the sum of available and locked points.

***

## Balance

The Account balance is calculated in real time and is composed of **points**, **lockedPoints**, and **totalPoints**.

API Request ...

| Field            | Description                                                                | Example usage                                   |
| ---------------- | -------------------------------------------------------------------------- | ----------------------------------------------- |
| **points**       | Currently available points that can be redeemed immediately.               | Check before a redemption (PayWithPoints).      |
| **lockedPoints** | Points credited but temporarily locked (e.g., refund period, manual hold). | Shown for transparency; cannot be redeemed yet. |
| **totalPoints**  | Sum of **points + lockedPoints**.                                          | Full balance view for analytics/UI.             |

Retrieve balances via the Account balance endpoint. For detailed management and testing, see the **API Reference**.

***

## Mandatory vs. optional data

| Field Group        | Mandatory? | Examples / Notes                               |
| ------------------ | ---------- | ---------------------------------------------- |
| **points**         | Mandatory  | Current available balance.                     |
| **lockedPoints**   | Optional   | Points held back until validity date.          |
| **totalPoints**    | Mandatory  | Sum of points + lockedPoints.                  |
| **Bookings**       | Mandatory  | Records of earn, burn, storno, or adjustments. |
| **Validity rules** | Optional   | Rules that define lock periods, expirations.   |

***

## Dependencies

| Object                | Relationship to Loyalty Points                           | Why it matters                               |
| --------------------- | -------------------------------------------------------- | -------------------------------------------- |
| **Account**           | Points are stored at Account level.                      | Central balance for earn/burn.               |
| **Transactions**      | Transactions generate Bookings that credit/debit points. | Defines how many points are earned or spent. |
| **Coupons**           | Can grant extra points, multipliers, or discounts.       | Drives promotions and campaign rules.        |
| **Bookings**          | Detailed records of point movements.                     | Provides full history for auditing.          |
| **Interaction Point** | Origin of the transaction that created points.           | Enables channel/store-level reporting.       |
| **Partner/Store**     | Business context for points earned or redeemed.          | Enables entity-level KPIs.                   |

***

## Lifecycle scenarios

| Action            | Description                                       | Impact                                 |
| ----------------- | ------------------------------------------------- | -------------------------------------- |
| **Earn points**   | Created via EARNTRANSACTION or coupon multiplier. | Increases balance; part may be locked. |
| **Redeem points** | PayWithPoints transaction debits points.          | Decreases available balance.           |
| **Lock points**   | New points may be locked until validity date.     | Prevents immediate redemption.         |
| **Expire points** | Points expire when validity ends.                 | Reduces balance; visible in history.   |
| **Adjust points** | Manual or automated adjustment booking.           | Used for corrections or goodwill.      |

***

## Database tables

| Table / View         | Purpose                                                      | Key fields                                               |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| **account_balance**  | Stores available, locked, and total points per Account.      | `account_id`, `points`, `locked_points`, `total_points`. |
| **account_booking**  | Records all point bookings (earn, burn, storno, adjustment). | `booking_id`, type, points, transaction_id, coupon_id.   |
| **account_snapshot** | Provides historical views of balances.                       | Snapshot timestamps, status.                             |

***

## Managing Loyalty Points via API

Common actions:

* **Get balance** of an Account → [`GET /accounts/{accountId}/balance`](https://doc.convercus.io/reference)
* **List bookings** for an Account → [`GET /accounts/{accountId}/bookings`](https://doc.convercus.io/reference)
* **Earn points** via a transaction → [`POST /transactions`](https://doc.convercus.io/reference)
* **Redeem points** via PayWithPoints → [`POST /transactions`](https://doc.convercus.io/reference)
* **Adjust points** via manual booking → [`POST /accounts/{accountId}/bookings`](https://doc.convercus.io/reference)

All API calls require OAuth authentication.

***

## Example Response – Account Balance

```json
{
  "points": 250,
  "lockedPoints": 50,
  "totalPoints": 300
}
```

***

## Operations & support notes

| Topic                    | Guidance                                                                |
| ------------------------ | ----------------------------------------------------------------------- |
| **Locking points**       | Used for refund periods, fraud prevention, or delayed activation.       |
| **Expiration**           | Expired points are removed automatically based on program rules.        |
| **Goodwill adjustments** | Support can manually add or remove points via booking APIs.             |
| **Booking history**      | Always consult account_booking to see exact sources of point movements. |

***

## Analytics & KPIs

Examples of Loyalty Point-related KPIs:

* **Total points earned** – across program or by Partner.
* **Total points redeemed** – amount burned by customers.
* **Locked vs. available ratio** – share of points currently restricted.
* **Expired points** – value of points that lapsed unused.
* **Average earn per transaction** – points generated per purchase.

***

## Next steps

Continue to **Coupons**, which explains how promotions, multipliers, and discounts interact with transactions and loyalty points.
