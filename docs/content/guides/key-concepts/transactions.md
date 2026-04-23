# Transactions

A **Transaction** records commercial activity sent to Convercus, such as a purchase, return, or pay-with-points checkout flow.

Transactions can be anonymous or account-linked. Anonymous transactions preserve commercial history without loyalty account context. Account-linked transactions attach the activity to an account so it can affect loyalty outcomes.

## Why It Matters

Transactions are how commercial events enter the loyalty system. They carry receipt context, product identifiers, totals, and interaction context that rating and incentive behavior depend on.

The published transaction types are:

- `EARNTRANSACTION`
- `PAYWITHPOINTSTRANSACTION`

## How It Relates To Other Concepts

- **Account**: Account-linked transactions attach loyalty activity to an account.
- **Booking**: A transaction can lead to bookings, but bookings are the account-side point movements.
- **Coupon**: Coupon behavior can affect transaction outcome when redemption depends on basket context.
- **Interaction Point**: Requests are evaluated in interaction context, which identifies where the transaction originates.

## In Practice

Use transactions for completed commercial events that Convercus should evaluate or store. Keep the external transaction reference stable across systems so duplicate handling and downstream reconciliation stay predictable.

Use the [Transaction Service](/guides/usage/capabilities/transaction-service) for transaction-surface behavior and the scenario guides for the recommended earn and spend flows.

## Related Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions)
- [Pay With Points](/guides/usage/scenarios/pay-with-points)
- [Transaction API reference](/transaction)
