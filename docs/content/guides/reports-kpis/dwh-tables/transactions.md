# DWH Tables: Transactions

This page documents the transaction-focused reporting read models stored in the `convercus-analytics` warehouse. It covers transaction headers, line items, tender items, and the daily aggregate table used for higher-level reporting.

## What this domain covers

The Transactions domain in reporting captures commerce activity, loyalty-linked transaction context, item-level detail, payment detail, and a pre-aggregated daily summary for common reporting use cases.

## Reporting objects in this domain

- `transaction`: Base transaction rows synchronized into reporting.
- `transaction_line_item`: Item-level transaction detail.
- `transaction_tender_item`: Payment and tender-level transaction detail.
- `transaction_aggregate_daily`: Daily aggregate table grouped for reporting and BI use cases.

## Tables

## `transaction`

| Column Name           | Column Description                                                             | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --------------------- | ------------------------------------------------------------------------------ | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                    | Convercus transactionId                                                        | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| interaction_id        | Accesspoint used to communicate with the Convercus API (…)                     | text                        | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| partner_id            | Convercus partnerId                                                            | uuid                        | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| store_id              | Convercus storeId                                                              | uuid                        | store             | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| account_id            | Convercus accountId                                                            | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| identifier_code       | Identifier used during the transaction                                         | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| transaction_time      | Time and date of when the transaction was processed.                           | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| value_time            | Time and date of value creation.                                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| transaction_type      | Category of the transaction being processed.                                   | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| points                | Numerical value of points being earned or consumed in this transaction.        | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| extra_points          | Numerical value of extra points.                                               | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| base_points           | Base value of these points earned in this transaction.                         | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| amount                | Actual amount of points earned before rounding off the points.                 | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| point_relevant_amount | Bill amount only relevant to valid points.                                     | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| currency_code         | Code for the currency in which the transaction is happening.                   | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| reason                | Reason for this transaction. It is usually a message template being displayed. | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| linked_transaction    | Other transactions that are being linked to this transaction.                  | json                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| last_event_type       | Type of the most recent event.                                                 | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at            | Record creation.                                                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at            | Last record update.                                                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| rating_coupon_ids     | Coupon IDs used for rating-related transaction context.                        | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| external_id           | External identification code.                                                  | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| tax_rate              | Rate of tax applied for this transaction.                                      | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at     | Last record update in DWH.                                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |
| incentivation_time    | Time when anonymous transaction was linked to an account.                      | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| coalition_programs    | Coalition program data payload.                                                | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       |               | 🔴    | NULL       |

***

## `transaction_line_item`

| Column Name                | Column Description                            | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value   |
| -------------------------- | --------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ------------ |
| id                         | Convercus transactionLineItemId               | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL         |
| sequence_number            | Sequential numbers: position of the line item | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| description                | Article name                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| actual_sales_unit_price    | Unit price                                    | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| extended_amount            | Unit price multiplied by quantity             | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| point_relevant             | Whether amount is point relevant              | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| points                     | Points earned                                 | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| extra_points_by_coupon_id  | Extra points attributed to a coupon ID        | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| base_points_not_rounded    | Base points (not rounded)                     | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| base_points                | Rounded base points                           | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| tax_rate                   | Tax rate                                      | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| currency_code              | Currency                                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| type                       | SALE or RETURN                                | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | SALE, RETURN |
| quantity                   | Quantity                                      | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| merchandise_group_code     | Merchandise group code                        | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| merchandise_group_name     | Merchandise group name                        | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| merchandise_sub_group_code | Subgroup code                                 | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| merchandise_sub_group_name | Subgroup name                                 | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| extra_points               | Extra points                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| transaction_id             | Convercus transactionId                       | uuid                        | transaction       | id                 | 🔴             | 🟢             | 🟢       | NULL          | 🔴    | NULL         |
| created_at                 | Creation timestamp                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL         |
| updated_at                 | Last update                                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL         |
| item_id                    | Article ID                                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| record_changed_at          | DWH timestamp                                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL         |
| brand_code                 | Brand code                                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |
| brand_name                 | Brand name                                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL         |

***

## `transaction_tender_item`

| Column Name       | Column Description            | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------- | ----------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                | Convercus transactionTenderId | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| sequence_number   | Tender item position          | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| tender_type       | Tender type                   | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| tender_id         | Code of tender method         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| amount            | Amount paid                   | numeric(13,2)               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| tax_rate          | Tax rate                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| currency_code     | Currency                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| transaction_id    | Convercus transactionId       | uuid                        | transaction       | id                 | 🔴             | 🟢             | 🟢       | NULL          | 🔴    | NULL       |
| created_at        | Record creation               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at        | Last record update            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at | Last record update in DWH     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `transaction_aggregate_daily`

| Column Name           | Column Description                                     | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value      | Index | Enum Value                       |
| --------------------- | ------------------------------------------------------ | --------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------------ | ----- | -------------------------------- |
| id                    | Convercus transactionAggregateDailyId                  | uuid      |                   |                    | 🟢             | 🔴             | 🟢       | uuid_generate_v4() | 🔴    | NULL                             |
| created_at_date       | Creation date of the record                            | date      |                   |                    | 🔴             | 🔴             | 🟢       | NULL               | 🟢    | NULL                             |
| count_transaction     | Number of transactions                                 | bigint    |                   |                    | 🔴             | 🔴             | 🟢       | NULL               | 🔴    | NULL                             |
| amount                | Total amount aggregated                                | numeric   |                   |                    | 🔴             | 🔴             | 🟢       | NULL               | 🔴    | NULL                             |
| point_relevant_amount | Total point-relevant amount                            | numeric   |                   |                    | 🔴             | 🔴             | 🔴       | NULL               | 🔴    | NULL                             |
| transaction_type      | Type of transaction (EARNTRANSACTION, BURNTRANSACTION) | text      |                   |                    | 🔴             | 🔴             | 🟢       | NULL               | 🔴    | EARNTRANSACTION, BURNTRANSACTION |
| loyalty               | Whether transaction has account (TRUE/FALSE)           | boolean   |                   |                    | 🔴             | 🔴             | 🟢       | NULL               | 🔴    | NULL                             |
| partner_id            | Convercus partnerId                                    | uuid      | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL               | 🟢    | NULL                             |
| store_id              | Convercus storeId                                      | uuid      | store             | id                 | 🔴             | 🔴             | 🔴       | NULL               | 🟢    | NULL                             |
| status_level_id       | Convercus statusLevelId                                | uuid      | status_level      | id                 | 🔴             | 🔴             | 🔴       | NULL               | 🟢    | NULL                             |

## Notes and caveats

- `transaction_aggregate_daily` is a pre-aggregated reporting table, not a view over raw rows returned at query time.
- It is designed for daily rollups across transaction type, loyalty participation, and partner/store/status-level dimensions.
