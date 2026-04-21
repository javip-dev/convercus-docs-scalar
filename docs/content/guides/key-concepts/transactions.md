# Transactions

A **Transaction** records commercial activity sent to Convercus, such as a purchase or a pay-with-points flow.

## Why It Matters

Transactions are how commercial events enter the loyalty system. A transaction can be anonymous, or it can be linked to an account when the flow should affect loyalty state.

The published transaction types are:

- `EARNTRANSACTION`
- `PAYWITHPOINTSTRANSACTION`

## How It Relates To Other Concepts

- **Account**: Account-linked transactions attach loyalty activity to an account.
- **Booking**: Transactions can create bookings, but they are not the balance themselves.
- **Coupon**: Coupon behavior can affect transaction outcome, especially when redemption depends on transaction context.
- **Interaction Point**: Requests are evaluated in interaction context, which identifies where the transaction originates.

## What Integrators Usually Do With It

- create an earn transaction for a completed purchase
- preview a transaction before persisting it
- create a pay-with-points transaction when the account has enough spendable balance
- retrieve or list transactions after submission

Use preview when you need validation without committing the write. After create, allow for short read-after-write lag where the integration guides call that out.

## Related Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions)
- [Transaction API reference](/transaction)
