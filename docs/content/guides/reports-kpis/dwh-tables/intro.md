# DWH Table Overview

These tables and views are the complete client-oriented catalog for the tenant-scoped reporting warehouse used by the Reporting API and CSV exports. They describe queryable warehouse objects and projections, not which upstream service owns the original business records.

Some supporting and operational objects are included in a separate appendix for catalog completeness. Treat those objects as synchronization, reconciliation, or operational support data rather than primary business reporting models unless Convercus explicitly recommends them for your use case.

## Catalog reliability

This catalog is maintained from the current Convercus reporting warehouse schema. It describes the queryable tables and views available for reporting use.

For endpoint behavior, request parameters, authentication, response formats, pagination, filtering, and exports, use the [Reporting API reference](/report). These pages focus on warehouse objects and their columns.

## How to use this section

Use the domain pages to understand which warehouse objects exist, what they represent, and which columns are available.

- [Accounts](./accounts): account state, point bookings, identifiers, snapshots, status levels, balances, and account-user joins.
- [Coupon](./coupon): coupon definitions, history, account coupons, assignments, batches, promo-code redemptions, and redemption projections.
- [Transactions](./transactions): transaction headers, line items, tender items, and daily aggregates.
- [Shared Reference Models](./others): membership, partner, store, interaction point, and user dimensions.
- [Status and Scoring](./status-and-scoring): status-level configuration plus RFM and segment reporting support.
- [Push and Engagement](./push-and-engagement): push tokens, push permissions, notifications, targets, and tracking events.
- [Content](./content): news posts and news assignment rows.
- [Operational Appendix](./operational): sync, reconciliation, and clearing support objects.

## Domain map

### Accounts and loyalty balance models

- `account`
- `account_booking`
- `account_identifier`
- `account_level_booking`
- `account_status_level`
- `account_snapshot`
- `account_balance` (view)
- `account_user` (view)

### Coupon and redemption models

- `coupon`
- `coupon_history`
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

### Status and scoring models

- `status_level_set`
- `status_level`
- `analytics.scoring_rfm`
- `analytics.segment_name`

### Push and engagement models

- `push_token`
- `account_push_permissions` (view)
- `push_notification`
- `push_target`
- `tracking_event`

### Content models

- `news_post`
- `news_assign`

### Operational appendix

- `sync`
- `sync_count`
- `sync_exec_error`
- `clearing.account_booking_clearing`
- `clearing.booking_corrections`
- `clearing.burn_origins_bookings`
- `clearing.burn_origins` (view)
- `clearing.store_admin_mapping`

## Notes on tables vs views

Base tables store reporting rows synchronized into the tenant warehouse. Views expose derived reporting projections assembled from one or more base tables. When a page documents a view, column names reflect the projection returned by the view definition rather than an independently stored table schema.
