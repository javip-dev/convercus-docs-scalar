# DWH Tables: Operational Appendix

These objects support synchronization, reconciliation, clearing, and operational checks. They are included for catalog completeness. They are not stable primary business reporting models unless a Convercus contact explicitly recommends them for your use case.

## Operational objects in this appendix

- `sync`
- `sync_count`
- `sync_exec_error`
- `clearing.account_booking_clearing`
- `clearing.booking_corrections`
- `clearing.burn_origins_bookings`
- `clearing.burn_origins` (view)
- `clearing.store_admin_mapping`

## Tables

## `sync`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Sync row identifier | integer | | | 🟢 | 🔴 | 🟢 | generated | 🔴 | NULL |
| status | Sync status | sync_status_enum | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| type | Sync type | sync_type_enum | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| start_at | Sync start timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| finish_at | Sync finish timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| from | Sync window start | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| to | Sync window end | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| hours | Sync window length in hours | decimal | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| task_id | Sync task identifier | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| with_errors | Whether the sync completed with errors | boolean | | | 🔴 | 🔴 | 🔴 | FALSE | 🔴 | NULL |

***

## `sync_count`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Sync count row identifier | integer | | | 🟢 | 🔴 | 🟢 | generated | 🔴 | NULL |
| table_name | Table checked during reconciliation | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| service_record_count | Source-service record count | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| analytics_record_count | Analytics warehouse record count | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| difference | Difference between source and analytics counts | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| found_records_at | Timestamp when counts were collected | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |

***

## `sync_exec_error`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Sync execution error identifier | character varying | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| task_id | Sync task identifier | character varying | sync | task_id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| type | Error type | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| context | Error context | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| thrown_at | Timestamp when the error was thrown | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| affectedRecords | Number of records affected by the error | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| error_key | Error key | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| error_description | Error description | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |

***

## `clearing.account_booking_clearing`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| booking_id | Account booking identifier | uuid | account_booking | id | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| account_id | Convercus accountId | uuid | account | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| interaction_id | Interaction identifier | character varying | interaction_point | interaction_id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| user_name | Last modified by | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| partner_id | Convercus partnerId | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| store_id | Convercus storeId | uuid | store | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| booking_time | Booking timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| value_time | Value timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| booking_type_code | Booking type code | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| reason | Booking reason | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| merged_from | Merged-from account identifier | uuid | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| reference_id | Legacy reference identifier | uuid | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| booking_type | EARN or BURN booking classification | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| created_at | Source record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| updated_at | Source record update | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| coupon_id | Convercus couponId | uuid | coupon | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| points | Booking points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| transaction_id | Convercus transactionId | uuid | transaction | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| from_date | Clearing period start | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| to_date | Clearing period end | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| entry_changed_at | Clearing entry change timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |

***

## `clearing.booking_corrections`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| booking_id | Corrected booking identifier | uuid | account_booking | id | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| partner_id | Convercus partnerId | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| store_id | Convercus storeId | uuid | store | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| booking_type | Booking type | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| booking_type_code | Booking type code | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| points | Corrected points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| user_name | Last modified by | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| comment | Correction comment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| entry_changed_at | Clearing entry change timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |

***

## `clearing.burn_origins_bookings`

This table stores burn-to-earn origin attribution rows used by clearing.

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Clearing row identifier | integer | | | 🟢 | 🔴 | 🟢 | generated | 🔴 | NULL |
| burn_booking_id | Burn booking identifier | uuid | account_booking | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_account_id | Burn account identifier | uuid | account | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_booking_time | Burn booking timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_created_at | Burn creation timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_value_time | Burn value timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_order_time | Burn order timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_booking_type | Burn booking type | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_booking_type_code | Burn booking type code | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_points | Burn points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_interaction_id | Burn interaction identifier | varchar | interaction_point | interaction_id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_user_name | Burn user name | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_partner_id | Burn partner identifier | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_store_id | Burn store identifier | uuid | store | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_reason | Burn reason | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_merged_from | Burn merged-from identifier | uuid | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_reference_id | Burn reference identifier | uuid | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_coupon_id | Burn coupon identifier | uuid | coupon | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_transaction_id | Burn transaction identifier | uuid | transaction | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| burn_rank | Burn attribution rank | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| burn_accum_points | Burn accumulated points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_booking_id | Earn booking identifier | uuid | account_booking | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_account_id | Earn account identifier | uuid | account | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_booking_time | Earn booking timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_created_at | Earn creation timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_value_time | Earn value timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_order_time | Earn order timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_booking_type | Earn booking type | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_booking_type_code | Earn booking type code | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_points | Earn points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_interaction_id | Earn interaction identifier | varchar | interaction_point | interaction_id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_user_name | Earn user name | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_partner_id | Earn partner identifier | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_store_id | Earn store identifier | uuid | store | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_reason | Earn reason | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_merged_from | Earn merged-from identifier | uuid | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_reference_id | Earn reference identifier | uuid | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_coupon_id | Earn coupon identifier | uuid | coupon | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_transaction_id | Earn transaction identifier | uuid | transaction | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_rank | Earn attribution rank | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_accum_points | Earn accumulated points | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_line_for_burn | Earn line used for burn attribution | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| earn_accum_points_for_burn | Earn accumulated points for burn attribution | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| acc_earn_corrected_for_burn | Corrected earn accumulator flag/value | integer | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| remainder_after_burn | Remainder after burn | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| remainder_before_burn | Remainder before burn | bigint | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| earn_burned_points | Earn points consumed by the burn | bigint | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| from_date | Clearing period start | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| to_date | Clearing period end | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| entry_changed_at | Clearing entry change timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |

## Views

## `clearing.burn_origins`

`clearing.burn_origins` is a view with the same business projection columns as `clearing.burn_origins_bookings`, excluding the generated table-only storage identity where applicable. Use the `clearing.burn_origins_bookings` column list as the column reference for burn/earn attribution fields.

***

## `clearing.store_admin_mapping`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| user_name | Store admin user name | text | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| partner_id | Convercus partnerId | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| store_id | Convercus storeId | uuid | store | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| comment | Mapping comment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| entry_changed_at | Mapping entry change timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
