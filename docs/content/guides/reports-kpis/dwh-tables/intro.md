# DWH Table Overview

These tables and views back the tenant-scoped reporting read models served by the Reporting API and its CSV exports. They describe how reporting data is projected in the warehouse, not which service owns the underlying business records.

## Source of truth

The source of truth for this section is the `convercus-analytics` repository, which owns the reporting read model and the `report` runtime. Use the following artifacts in this order when verifying details:

- `convercus-analytics` entity definitions for base tables
- `convercus-analytics` view definitions for derived reporting projections
- `convercus-analytics` migrations and column comments for schema intent
- [Reporting API reference](/report) for the public reporting contract

## How to use this section

Use the domain pages to understand which reporting objects exist, what they represent, and which columns are available in the read model. Treat these pages as warehouse and projection documentation, not as a replacement for the API reference.

- Use the API reference for endpoint paths, pagination, and export behavior.
- Use the internal Reporting Service guide for architecture, ingestion, and operational context.
- Use these DWH pages for object-level reporting schema details.

## Domain map

### Accounts and loyalty balance models

- `account`
- `account_booking`
- `account_identifier`
- `account_balance` (view)
- `account_user` (view)

### Coupon and redemption models

- `coupon`
- `account_coupon`
- `account_coupon_activations`
- `account_coupon_assigment`
- `coupon_batch`
- `promocode_redemption`
- `coupon_redemption` (view)

### Transaction and aggregate models

- `transaction`
- `transaction_line_item`
- `transaction_tender_item`
- `transaction_aggregate_daily`

### Shared reference models

- `membership`
- `partner`
- `store`
- `interaction_point`
- `user`

## Notes on tables vs views

Base tables store reporting rows synchronized into the tenant warehouse. Views expose derived reporting projections assembled from one or more base tables. When a page documents a view, column names reflect the projection returned by the view definition rather than an independently stored table schema.
