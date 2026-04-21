# Partner

A **Partner** is a business structure inside a Convercus program. Partners are used to model participating entities and to provide commercial context for loyalty activity.

## Why It Matters

Partners help organize where loyalty activity belongs from a business perspective. They are relevant when a program needs reporting, targeting, eligibility, or operational separation by participating entity.

## How It Relates To Other Concepts

- **Store**: Stores are optional outlets under a partner.
- **Interaction Point**: Interaction points can be scoped at partner level or below it.
- **Transaction**: Transaction reads can be enriched with partner context when that structure is available.
- **Coupon**: Coupon rules and targeting can depend on partner context.

## What Integrators Usually Do With It

- create or update partner structures inside a program
- use partner context for reporting and targeting
- group stores and interaction points under the right business entity

Partner, store, and interaction-point management belong to the programs surface in the published API references, not to a separate standalone partner-only API.

## Related Guides

- [Transaction Service](/guides/usage/capabilities/transaction-service)
- [Programs API reference](/programs)
- [Search API reference](/search)
