# Identify a Customer at POS or Checkout

## What This Scenario Covers

Use this flow when a channel needs to identify a loyalty customer before earning, redeeming, showing balance, or applying account-specific offers.

The goal is to resolve the loyalty account with the shortest reliable path and avoid broad search unless the channel has no direct identifier.

## When To Use It

Use this scenario when:

- a customer presents a card, barcode, account number, or other loyalty identifier
- a checkout needs the account before earn, spend, or coupon flows
- a support or app flow needs to find the right loyalty account
- the channel may need user profile data after account identification

## Actors and Inputs

- POS, webshop, mobile app, or support tool
- account id or loyalty identifier when available
- search text only when identifier-first resolution is not enough
- current program and interaction context

## Recommended Flow

```mermaid
flowchart TD
    A[Customer presents identity signal] --> B{Account id or identifier available?}
    B -->|Yes| C[Resolve account directly]
    B -->|No| D[Search supported indexes]
    C --> E{Need profile or membership context?}
    D --> E
    E -->|No| F[Continue loyalty flow with accountId]
    E -->|Yes| G[Read account details or user profile]
    G --> F
```

Recommended order:

1. Resolve the account directly when the channel has an account id or identifier.
2. Use search only when direct resolution is not possible or when the user experience intentionally supports fuzzy lookup.
3. Inspect account status before continuing with spend or coupon flows.
4. Read user profile data only when the channel needs profile fields; many checkout flows only need account state.

## Key Endpoints and Fields

| Step | Use | Endpoint | Key fields / notes |
| --- | --- | --- | --- |
| 1 | Resolve by account id or identifier | `GET /accounts/{accountId}` | The Account API describes this path as accepting an account id or an identifier. Capture the returned `accountId` and status. |
| 2 | Resolve through v2 account path | `GET /v2/accounts/{accountId}` | Use when following the v2 account read contract; the path parameter is the provided account identifier. |
| 3 | Search when direct resolution is not enough | `POST /search` | Use `type` to narrow results when possible, `limit` to control result count, and `extended` only when preview data is not enough. |
| 4 | Inspect account identifiers after resolution | `GET /accounts/{accountId}/identifiers` | Use after the account is known to review active or locked identifiers. |
| 5 | Read optional profile data | `GET /users/{userId}` | Use only when the flow needs profile fields and already has the `userId`. |

## Key Decisions

### Do I need user data to run loyalty flows?

Not always. Checkout flows often need account state, balance, coupon context, or transaction context, not the full user profile.

### When should search be used?

Use search as a fallback or support-tool behavior. Identifier-first account resolution is more predictable for POS and checkout flows.

### What should be checked after identification?

Check account status before spend or coupon flows. A resolved account can still be blocked for some operations depending on state.

## Failure Modes and Edge Cases

- A successful identifier or account lookup does not mean the account is eligible for every operation.
- Search can return multiple domain types. Narrow the search when the goal is account identification.
- Locked identifiers and locked accounts are different concerns.
- User profile data may be absent or incomplete in account-first programs.

## Related Capability Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Search Service](/guides/usage/capabilities/search-service)
- [User Service](/guides/usage/capabilities/user-service)

## Related API References

- [Account API reference](/account)
- [Search API reference](/search)
- [User API reference](/user)
