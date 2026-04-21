# Identification and Search FAQ

## Should identification start from account, identifier, or user?

For loyalty flows, start from the account or one of its identifiers whenever possible. The account is the durable loyalty container used for balances, transactions, and coupons.

## Do I need to read user data at checkout?

Usually no. If the channel only needs to earn, redeem, or inspect loyalty state, the account or identifier is often enough. Only read user data when the channel genuinely needs personal profile or consent details.

## When should search be used?

Use search as a fallback when the customer cannot present the identifier directly. It should not be the default path when a card code, app code, or account id is already available.

## Should search be filtered to a domain?

Yes, usually. When the goal is customer identification for loyalty operations, filtering search to `ACCOUNT` helps avoid noisy results from unrelated domains.

## What is the difference between account, user, and membership?

- `Account` is the loyalty object used for transactions, balances, and coupon visibility.
- `User` is the program-scoped profile object with personal data.
- `Membership` links the two and carries relationship and opt-in state.

## Can an account exist without a registered user?

Yes. Some program models allow anonymous or not-yet-registered account usage first, with profile linkage added later.

## What should be checked after the account is resolved?

Check the account status before continuing with earn, spend, or redemption flows. A resolved account is not automatically an eligible account.

## Related Capability Guides

- [Account Service](/guides/usage/capabilities/account-service)
- [Search Service](/guides/usage/capabilities/search-service)
- [User Service](/guides/usage/capabilities/user-service)

## Related API References

- [Account API reference](/account)
- [Search API reference](/search)
- [User API reference](/user)
