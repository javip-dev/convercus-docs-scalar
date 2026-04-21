# Interaction Point

An **Interaction Point** is the request or channel origin context used by Convercus APIs. Examples can include POS systems, checkout channels, web shops, or apps.

## Why It Matters

Published Convercus APIs commonly require the `interaction-id` header. That header tells the platform which configured interaction point is making the request.

Interaction point context matters because it helps determine where an operation comes from and which business context should be applied around that request.

## How It Relates To Other Concepts

- **Transaction**: Transactions are evaluated in interaction context.
- **Partner**: An interaction point can be part of partner-level business structure.
- **Store**: An interaction point can be attached at store level when the program models outlet-specific channels.
- **Program context**: Interaction points are managed in the programs surface of the published references.

## What Integrators Usually Do With It

- send `interaction-id` on published API calls
- map each calling client or channel to the correct configured interaction point
- use interaction context consistently across account, user, transaction, coupon, and search flows

Interaction points are not account identifiers. Keep channel origin context separate from account lookup handles such as card codes, app codes, external codes, or account IDs.

## Related Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Send Earn Transactions](/guides/usage/scenarios/send-earn-transactions)
- [Programs API reference](/programs)
