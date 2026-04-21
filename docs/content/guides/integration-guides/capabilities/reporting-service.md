# Reporting Service

The Reporting service gives clients tenant-scoped loyalty reports and CSV exports. It is the read side of the reporting system, so you use it to inspect data that has already been synchronized from the source domains. For the full contract surface, see the [Reporting API reference](/report).

## What This Capability Does

Use the Reporting service when you need to:

- list report data with cursor pagination
- export the same report families as CSV
- inspect account, coupon, membership, partner, store, transaction, user, push-token, interaction-point, and news data
- work with report views instead of raw source-service records

## Key Concepts

### Report families

The v4 surface is grouped by entity family. The main families are:

| Family | Examples | What it is for |
|---|---|---|
| Accounts | account, account balance, account booking, account coupon, account coupon activations, account identifier, account level booking, account snapshot, account status level, account user | Account state and account-linked reporting |
| Loyalty | coupon, coupon redemption, membership, partner, store, transaction | Loyalty activity, distribution, and transaction analysis |
| Identity | user, push token | User and device-token reporting |
| Engagement | interaction point | Engagement reporting |
| Content | news post, news assign | Content publication and assignment reporting |

### Cursor pagination

Report list endpoints are cursor-paginated. Use the cursor parameters the API expects, not offset paging.

### CSV export

Most report families include a matching `/export` endpoint. The export path uses the same report family and the same filter shape, but returns CSV instead of a paginated JSON response.

## Common Workflows

### List a report family

Pick the entity family that matches the question you want to answer, then call the list endpoint for that family.

Examples:

- account balances and account bookings for account activity
- coupon redemptions for redemption analysis
- transactions for purchase and movement analysis
- news posts and news assignments for content reporting

### Export a report

Use the `/export` endpoint when you need the same report data in CSV form for manual analysis, downloads, or downstream processing.

Treat export as the same report family, not a separate data source.

### Handle freshness

Treat reporting as eventually consistent with the upstream systems. If the source service just wrote a change, the report may not show it immediately.

## Client-Relevant Caveats and Constraints

- Reporting is read-only. It is not the source of truth for writes.
- Some report families require partner-scoped access in addition to bearer auth.
- `account-balance` does not allow `recordChangedAt` sorting.
- Exports are available on the same family shape as the list endpoint, so you do not need a separate mental model for them.
- If a report looks stale, the usual cause is sync lag between the source domains and the tenant read model.

## Related Reference and Next Steps

- [Reporting API reference](/report) for endpoints and schemas
- [Account Service](/guides/usage/capabilities/account-service) for account-side source behavior
- [Coupon Service](/guides/usage/capabilities/coupon-service) for coupon and redemption source behavior
- [Transaction Service](/guides/usage/capabilities/transaction-service) for transaction-side source behavior
- [Reporting Overview](/guides/reports-kpis/reporting-overview) for the KPI catalog and DWH reporting docs
