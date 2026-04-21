# Search Service

Search Service lets clients search the program-scoped Convercus indexes for coupon, account, user, store, partner, and interaction-point data. Results are grouped by domain type and ordered by relevance. For the full contract surface, see the [Search API reference](/search).

## What This Capability Does

Use Search Service when you need to:

- search across all supported domains from one request
- narrow the search to a single domain with `type`
- get a short preview of the matching record by default
- request the full indexed object with `extended=true`
- cap result size with `limit`

## Key Concepts

### Program scope

Search always runs inside a program context. Results from a different program should not appear in a correct response.

### Domain type

The optional `type` filter restricts the search to one supported domain. Omit it to search everything that is indexed for the current program.

### Preview versus extended results

The normal response is preview-oriented and keeps the payload small. `extended=true` returns the full indexed object for each hit.

### Relevance ordering

Search results are relevance-ranked. The service does not return an arbitrary list.

### Search limit

`limit` defaults to 10 and cannot exceed 100.

## Common Workflows

### Search everything

Start with the search term only when you want the service to fan out across all supported domains. This is the fastest path when the caller does not already know which entity type to expect.

### Restrict to one domain

Use `type` when the integration already knows the target entity. That keeps the response smaller and makes the result set easier to interpret.

### Inspect the full indexed object

Use `extended=true` when you need the raw indexed source instead of the short preview string. This is useful for debugging and for UI flows that need more than one-line display data.

## Client-Relevant Caveats and Constraints

- Search reads from derived Elasticsearch indexes, so fresh writes in the source system may not appear immediately.
- The search surface is read-only. It does not change the source records it indexes.
- Partner context can narrow results when present, so the same search term can return a smaller result set for different callers.
- `limit` is bounded to the range 1-100, with 10 as the default.
- The default preview response is intentionally smaller than the extended response, so choose `extended=true` only when the client actually needs the source payload.

## Related Reference and Next Steps

- [Search API reference](/search) for endpoints and schemas
- [Identification and Search FAQ](/guides/usage/faqs/identification-and-search-faq) for account-first lookup guidance
- [Account Service](/guides/usage/capabilities/account-service) when the search result is account-related
- [Coupon Service](/guides/usage/capabilities/coupon-service) when the search result is coupon-related
- [User Service](/guides/usage/capabilities/user-service) when the search result is user-related
