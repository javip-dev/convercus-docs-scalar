# DWH Tables: Accounts

This page documents the account-centric reporting read models exposed from the `convercus-analytics` warehouse. It covers base account records, booking projections, identifier mappings, and derived balance and account-user views.

## What this domain covers

The Accounts domain in reporting focuses on account state and account-linked loyalty activity. These objects are optimized for read and export use cases rather than transactional ownership.

## Reporting objects in this domain

- `account`: Base account record synchronized into the reporting warehouse.
- `account_booking`: Loyalty point booking rows linked to accounts, transactions, and coupons.
- `account_identifier`: Alternative identifiers attached to accounts.
- `account_level_booking`: Status-level point booking rows linked to accounts.
- `account_status_level`: Account status-level assignment rows.
- `account_snapshot`: Account point and status snapshot rows.
- `account_balance` (view): Derived points, locked points, and total points per account.
- `account_user` (view): Projection that joins account, membership, and user attributes.

## Tables

## `account`

| Column Name       | Column Description                                     | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                           |
| ----------------- | ------------------------------------------------------ | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ------------------------------------ |
| id                | Convercus accountId                                    | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                 |
| status            | Status of the Convercus account.                       | account_status_enum         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | ACTIVE, INACTIVE, LOCKED, TERMINATED |
| created_at        | Record creation.                                       | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                 |
| updated_at        | Last record update.                                    | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                 |
| interaction_id    | Accesspoint used to communicate with the Convercus API | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| user_name         | Last modified by                                       | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| last_event_type   | Most recent activity type on account level.            | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| record_changed_at | Last record update in DWH.                             | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                                 |
| custom_properties | Custom properties for an account.                      | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |

***

## `account_booking`

| Column Name       | Column Description                                                  | Data Type                   | Foreign Key Table  | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------- | ------------------------------------------------------------------- | --------------------------- | ------------------ | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                | Convercus bookingId                                                 | uuid                        |                    |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| account_id        | Convercus accountId                                                 | uuid                        | account            | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| interaction_id    | Accesspoint used to communicate with the Convercus API              | character varying           | interaction_point  | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| user_name         | Last modified by                                                    | text                        |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| store_id          | Convercus storeId                                                   | uuid                        | store              | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| partner_id        | Convercus partnerId                                                 | uuid                        | partner            | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| identifier_code   | FK to account_identifier.code or, in some tenant implementations, account_id | text                  | account_identifier | code               | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| booking_time      | Timestamp when booking happened                                     | timestamp without time zone |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| value_time        | Timestamp from which points are available                           | timestamp without time zone |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| booking_type_code | Type of booking (REV, COU, GWB, MRG, END, EXP …)                    | text                        |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| reason            | Manual reason for booking (also APP text)                           | text                        |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| merged_from       | Original account during merge                                       | text                        | account            | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| reference_id      | Deprecated legacy reference field                                  | text                        |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| booking_type      | EARN or BURN booking classification                                | text                        |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| locked            | Points locked before value_time                                     | boolean                     |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| storno            | Negative correction                                                 | boolean                     |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at        | Record creation                                                     | timestamp without time zone |                    |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at        | Last record update                                                  | timestamp without time zone |                    |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| coupon_id         | Convercus couponId                                                  | uuid                        | coupon             | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| points            | Points added or subtracted                                          | bigint                      |                    |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| transaction_id    | Convercus transactionId                                             | text                        | transaction        | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at | Last record update (DWH)                                            | timestamp without time zone |                    |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `account_identifier`

| Column Name            | Column Description                                        | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                             |
| ---------------------- | --------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | -------------------------------------- |
| id                     | Combination of identifierId and accountId converted to UUID | uuid                      |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                   |
| user_id                | Convercus userId of membership=OWNER                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| account_id             | Convercus accountId                                       | character varying           | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| identifier_id          | Convercus identifierId                                    | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                   |
| type                   | Type of identifier.                                       | identifier_type_enum        |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | APPCODE, CARDCODE, EXTERNALCODE, ID    |
| code                   | Identifier code                                           | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                   |
| displayCode            | Display code                                              | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| status                 | Identifier status                                         | identifier_status_enum      |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | ACTIVE, LOCKED, TERMINATED             |
| locked                 | Locked flag                                               | boolean                     |                   |                    | 🔴             | 🔴             | 🟢       | FALSE         | 🔴    | NULL                                   |
| created_at             | Created                                                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                   |
| updated_at             | Updated                                                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                   |
| interaction_id         | Interaction ID                                            | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| user_name              | Last modified by                                          | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| merged_from_account_id | Account ID before merge                                   | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| merged                 | Merge flag                                                | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | FALSE         | 🔴    | NULL                                   |
| last_event_type        | Last event                                                | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                   |
| record_changed_at      | Last change in DWH                                        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                                   |

## Views

## `account_balance`

| Column Name    | Column Description                      | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                           |
| -------------- | --------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ------------------------------------ |
| account_id     | Convercus accountId                     | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          |       | NULL                                 |
| account_status | Status of the Convercus account.        | account_status_enum         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          |       | ACTIVE, INACTIVE, LOCKED, TERMINATED |
| points         | Points available (`value_time <= now()`) | numeric                    |                   |                    | 🔴             | 🔴             | 🔴       | NULL          |       | NULL                                 |
| locked_points  | Locked points (`value_time > now()`)    | numeric                    |                   |                    | 🔴             | 🔴             | 🔴       | NULL          |       | NULL                                 |
| total_points   | Sum of available and locked points      | numeric                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          |       | NULL                                 |
| updated_at     | Latest update timestamp used by the view | timestamp without time zone |                  |                    | 🔴             | 🔴             | 🔴       | NULL          |       | NULL                                 |

***

## `account_user`

| Column Name       | Column Description               | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                           |
| ----------------- | -------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ------------------------------------ |
| account_id        | Convercus accountId              | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| status            | Status of the Convercus account  | account_status_enum         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | ACTIVE, INACTIVE, LOCKED, TERMINATED |
| account_custom_properties | Custom properties from the account table | jsonb               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| user_id           | Convercus userId                 | uuid                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| email_address     | Email address (from user table)  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| given_name        | Given name (from user table)     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| family_name       | Family name (from user table)    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| street_house_no   | Street and house number          | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| zip_code          | ZIP code                         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| city              | City                             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| country_code      | Country code                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| gender_code       | Gender code                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| phone             | Phone number                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| birth_date        | Birth date                       | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| created_at        | Created (user table)             | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| updated_at        | Updated (user table)             | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| record_changed_at | Last record update in DWH        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| interaction_id    | Interaction ID (from membership) | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| membership_id     | Membership ID                    | uuid                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| last_event_type   | Last event on membership         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       |               | 🔴    | NULL                                 |
| partner_id        | Partner ID (from membership)     | text                        | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| member_role       | Member role                      | membership_member_role_enum |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| allowed_opt_ins   | Allowed opt-ins                  | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| declined_opt_ins  | Declined opt-ins                 | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| anonymized        | User anonymized                  | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| custom_properties | Custom properties                | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |

## Notes and caveats

- `account_balance` and `account_user` are views, not base tables.
- `account_balance` is derived from `account` and `account_booking`.
- `account_user` is derived from `account`, `membership`, and `user`.
- `account_user.account_custom_properties` is projected from `account.custom_properties`.

***

## `account_level_booking`

| Column Name       | Column Description                                      | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------- | ------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                | Convercus accountLevelBookingId                         | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| account_id        | Convercus accountId                                     | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| admin_user_id     | Administrative user identifier                          | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| identifier_code   | Identifier code                                         | character varying           | account_identifier | code              | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| booking_time      | Timestamp when the status-level booking happened        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| value_time        | Timestamp from which status points are available        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| booking_type_code | Status-level booking type code                          | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | CCC, GWB, MRG, REV |
| points            | Status-level points accumulated in this booking         | bigint                      |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| reason            | Purpose or message template for this booking            | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| transaction_id    | Related transaction identifier                          | character varying           | transaction       | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| user_name         | Last modified by                                        | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| interaction_id    | Accesspoint used to communicate with the Convercus API  | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at        | Record creation                                         | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at        | Last record update                                      | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at | Last record update in DWH                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `account_status_level`

| Column Name         | Column Description                              | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ------------------- | ----------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                  | Convercus accountStatusLevelId                  | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| status_level_set_id | Status-level set identifier                     | uuid                        | status_level_set  | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| status_level_id     | Status-level identifier                         | uuid                        | status_level      | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| account_id          | Convercus accountId                             | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| username            | User identifier for this account-status change  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| interaction_id      | Accesspoint used to communicate with the API    | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| valid_to            | End of validity for the account status level    | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| created_at          | Record creation                                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at          | Last record update                              | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at   | Last record update in DWH                       | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `account_snapshot`

| Column Name       | Column Description                                  | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                           |
| ----------------- | --------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ------------------------------------ |
| id                | Convercus accountSnapshotId                         | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                 |
| points            | Available points captured by the snapshot           | bigint                      |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                 |
| locked_points     | Locked points captured by the snapshot              | bigint                      |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                 |
| status_points     | Status points captured by the snapshot              | bigint                      |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                 |
| status_level_id   | Current status-level identifier                     | uuid                        | status_level      | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                 |
| status            | Account status at snapshot time                     | account_status_enum         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | ACTIVE, INACTIVE, LOCKED, TERMINATED |
| created_at        | Record creation                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                 |
| updated_at        | Last record update                                  | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                 |
| record_changed_at | Last record update in DWH                           | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                                 |
