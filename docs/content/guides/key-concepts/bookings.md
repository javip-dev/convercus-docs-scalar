# Loyalty Points and Bookings

In Convercus, loyalty points are account-level value, and **Bookings** are the accounting records that explain how that value changed over time.

## Why It Matters

If your integration needs to understand balance, earn, spend, or reversal effects, you need to distinguish between:

- the **current balance view** on the account
- the **booking history** that records point movement

The published base account balance schema exposes:

- `points`
- `lockedPoints`

Treat the balance as current state and bookings as the historical accounting trail behind that state.

## How It Relates To Other Concepts

- **Account**: Points belong to the account, not directly to the user.
- **Transaction**: Transactions can create bookings when loyalty activity is processed.
- **Coupon**: Coupon-driven incentives can contribute to booking outcomes.
- **Balance-sensitive flows**: Locked points are not the same thing as freely spendable points.

## What Integrators Usually Do With It

- read current account balance before balance-sensitive actions
- inspect bookings to understand how points moved
- distinguish available points from locked points
- use booking and balance reads to explain earn, spend, or reversal outcomes

Do not treat the transaction record as the same thing as the balance. Transactions describe commercial activity; bookings and balances describe the loyalty accounting result.

## Related Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Pay With Points](/guides/usage/scenarios/pay-with-points)
- [Account API reference](/account)
