# Store

A **Store** is an optional outlet under a **Partner**. It is used when a program needs more specific business context than partner-level structure alone.

## Why It Matters

Stores let a program represent physical or digital outlets more precisely. They matter when reporting, targeting, or transaction enrichment should distinguish one outlet from another.

## How It Relates To Other Concepts

- **Partner**: Every store exists within partner structure.
- **Interaction Point**: Interaction points can be attached at store level for more precise origin context.
- **Transaction**: Transaction reads can include store context when the program projection resolves it.
- **Coupon**: Coupon rules may depend on store context when campaigns are outlet-specific.

## What Integrators Usually Do With It

- create stores under the correct partner
- use store context for reporting and targeting
- connect transaction-origin channels to the right outlet structure

Not every program needs store-level modeling. Use it when partner-level context is not precise enough for the integration or reporting needs.

## Related Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Programs API reference](/programs)
- [Search API reference](/search)
