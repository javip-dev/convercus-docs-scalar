# DWH Tables: Coupon

This page documents the coupon-oriented reporting read models stored in the `convercus-analytics` warehouse. It covers coupon definitions, account-coupon rows, batch assignment data, promo-code redemptions, and the derived coupon redemption view.

## What this domain covers

The Coupon domain in reporting captures coupon metadata and the projections used to analyze assignment, activation, and redemption behavior across tenant data.

## Reporting objects in this domain

- `coupon`: Base coupon definition rows synchronized into reporting.
- `coupon_history`: Historical coupon definition rows synchronized into reporting.
- `account_coupon`: Account-linked coupon rows used for usage and redemption analysis.
- `account_coupon_activations`: Activation timestamps for account coupons.
- `account_coupon_assigment`: Assignment rows, including batch and push-notification attributes.
- `coupon_batch`: Batch metadata used for mass coupon distribution.
- `promocode_redemption`: Base promo-code redemption table.
- `coupon_redemption` (view): Derived redemption projection enriched with partner, store, and coupon metadata.

## Tables

## `coupon`

| Column Name         | Column Description                                                                      | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value              | Index | Enum Value       |
| ------------------- | --------------------------------------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | -------------------------- | ----- | ---------------- |
| id                  | Convercus couponId                                                                      | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL                       | 🔴    | NULL             |
| coupon_title        | Title being displayed on the coupon.                                                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| coupon_subtitle     | Subtitle being displayed on the coupons.                                                | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| booking_text        | Text appearing at booking time, usually as a message template.                          | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| coupon_type         | Type of coupon being applied to an account.                                             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| external_code       | External code of the coupon for customers.                                              | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| trigger_type        | Type of event triggered when the coupon is applied.                                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| redeem_action_type  | Type of action performed during redemption.                                             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| value               | Numerical value of points.                                                              | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| activatable         | Activation status of the coupon.                                                        | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| created_at          | Record creation.                                                                        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL                       | 🟢    | NULL             |
| updated_at          | Last record update.                                                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL                       | 🟢    | NULL             |
| conditions          | Condition being applied to this coupon.                                                 | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| sponsor_type        | Type of sponsor for this coupon. (PROGRAM, CLIENT, PARTNER, STORE, INTERACTIONPOINT)    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| assignation_type    | Type of assignation to the coupon.                                                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| external_code_value | Value of the external code for this coupon.                                             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| external_code_type  | Type of external code for this coupon.                                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| managing_unit_id    | Identification code for the managing unit for this coupon.                              | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| managing_unit_type  | Type of managing unit for this coupon.                                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| custom_properties   | Custom properties of the coupon.                                                        | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| sponsor_id          | Identification code of the sponsor for this coupon.                                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| record_changed_at   | Last record update in DWH.                                                              | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()                      | 🟢    | NULL             |
| status              | Status of the coupon.                                                                   | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | ACTIVE'::character varying | 🔴    | DEFAULT : ACTIVE |
| name                | Technical name of the coupon.                                                           | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |

***

## `coupon_history`

| Column Name       | Column Description                                           | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value              | Index | Enum Value       |
| ----------------- | ------------------------------------------------------------ | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | -------------------------- | ----- | ---------------- |
| id                | Convercus couponHistoryId                                    | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL                       | 🔴    | NULL             |
| coupon_id         | Convercus couponId                                           | character varying           | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL                       | 🔴    | NULL             |
| coupon_title      | Title displayed on the coupon                                | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| coupon_subtitle   | Subtitle displayed on the coupon                             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| booking_text      | Text appearing at booking time                               | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| name              | Technical coupon name                                        | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| coupon_type       | Coupon type                                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| status            | Coupon status                                                | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | ACTIVE                     | 🔴    | DEFAULT : ACTIVE |
| external_code     | External coupon code                                         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| trigger_type      | Trigger type                                                 | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| redeem_action_type | Redeem action type                                          | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| value             | Coupon value                                                 | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| activatable       | Whether the coupon can be activated                          | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| sponsor_id        | Sponsor identifier                                           | uuid                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| conditions        | Coupon conditions                                            | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL                       | 🔴    | NULL             |
| created_at        | Record creation                                              | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL                       | 🟢    | NULL             |
| updated_at        | Last record update                                           | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL                       | 🟢    | NULL             |
| record_changed_at | Last record update in DWH                                    | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()                      | 🟢    | NULL             |

***

## `account_coupon`

| Column Name             | Column Description                       | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                                                             |
| ----------------------- | ---------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------------------------------------------------------------------- |
| account_id              | Convercus accountId                      | character varying           | account           | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| interaction_id          | Accesspoint used to communicate with API | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| coupon_id               | Convercus couponId                       | character varying           | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| usage_type              | Usage type                               | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | DISCOUNT, EXTRAPOINT, MULTIPLIER, REWARD                               |
| external_reference      | External reference                       | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| valid_from              | Valid from                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| valid_to                | Valid to                                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| state_level             | Required status level                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| points                  | Deprecated legacy points field           | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| custom_properties       | Custom properties                        | json                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| redeem_action_type      | Redeem action type                       | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | FIXEDPOINTACTION, MULTIPLIERACTION, DISCOUNTACTION, NOMINALDISCOUNTACTION |
| value                   | Value                                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| max_redeem_count        | Max redemptions per account              | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| max_redeem_count_global | Max redemptions global                   | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| redeem_count            | Redeem count (account)                   | integer                     |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| redeem_count_global     | Redeem count (global)                    | integer                     |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| created_at              | Created                                  | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                                                   |
| updated_at              | Updated                                  | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                                                                   |
| coupon_value            | Coupon value                             | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| external_code           | External code                            | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| trigger                 | Trigger                                  | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |
| id                      | eventId (PK)                             | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| account_coupon_id       | Unique combined ID                       | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                                                                   |
| record_changed_at       | DWH timestamp                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                                                                   |
| name                    | Technical coupon name                    | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                                                   |

***

## `account_coupon_activations`

| Column Name          | Column Description                  | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| -------------------- | ----------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                   | Convercus accountCouponId           | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| account_id           | Convercus accountId                 | uuid                        | account           | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| coupon_id            | Convercus couponId                  | uuid                        | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| activation_date_time | Last coupon activation/deactivation | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| created_at           | Record creation.                    | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at           | Last record update.                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at    | Last record update in DWH.          | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `account_coupon_assigment`

| Column Name              | Column Description                    | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ------------------------ | ------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                       | Convercus accountCouponId             | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| account_coupon_id        | Convercus accountCouponId             | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| account_id               | Convercus accountId                   | character varying           | account           | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| coupon_id                | Convercus couponId                    | character varying           | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| batch_id                 | Batch assignment ID                   | character varying           | coupon_batch      | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| valid_from               | Valid from                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| valid_to                 | Valid to                              | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| visible_from             | Visible from                          | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| visible_to               | Visible to                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| push_notification        | Push notification                     | boolean                     |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| push_date                | Push date                             | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| user_name                | Last modified by                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| interaction_id           | Accesspoint used                      | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at               | Created                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at               | Updated                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at        | DWH timestamp                         | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |
| account_redemption_limit | Max redemption count for this account | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |

***

## `coupon_batch`

| Column Name              | Column Description                                             | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ------------------------ | -------------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                       | Convercus CouponBatchId                                        | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| coupon_id                | Convercus couponId                                             | character varying           | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| selection_criteria       | Criteria of selection for the coupon batch.                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| init_date                | Time and date of initialization of this coupon batch.          | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| finish_date              | Time and date of the finishing of the coupon batch.            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| started_by               | User responsible for initialization of this coupon batch.      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| status                   | Status of the coupon batch.                                    | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| rows_count               | Number of rows being counted.                                  | integer                     |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| messages                 | Messages for the coupon batch.                                 | json                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| valid_from               | Time and date of validity of the coupon batch.                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| valid_to                 | Time and date of the end of validity of the coupon batch.      | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| visible_from             | Time and date from which the coupon batch is visible.          | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| visible_to               | Time and date at which the coupon batch stops being visible.   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| push_notification        | Status of push notification for the coupon batch.              | boolean                     |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| push_date                | Time and date of the push.                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at               | Record creation.                                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at               | Last record update.                                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| last_event_type          | Type of the most recent event on the coupon batch.             | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| user_name                | Last modified by                                               | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| interaction_id           | Accesspoint used to communicate with the Convercus API (…)     | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at        | Last record update in DWH.                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |
| account_redemption_limit | Number of times this couponId can be redeemed for this account | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |

***

## `promocode_redemption`

| Column Name       | Column Description                                             | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------- | -------------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                | Convercus promocode_redemption_id                              | character varying           |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| promo_code_id     | Convercus promoCodeId                                          | character varying           |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| promo_code        | Promocode used during the redemption                           | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| coupon_id         | Convercus couponId                                             | character varying           | coupon            | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| account_id        | Convercus accountId                                            | character varying           | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| batch_id          | Convercus batchId of the promo-code batch for unique promocodes | character varying          | coupon_batch      | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| interaction_id    | Accesspoint used to communicate with the Convercus API (…)     | character varying           | interaction_point | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| redemption_time   | Time of promocode redemption.                                  | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| created_at        | Record creation.                                               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at        | Last record update.                                            | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| record_changed_at | Last record update in DWH.                                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

## Views

## `coupon_redemption`

| Column Name       | Column Description                                           | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                                     |
| ----------------- | ------------------------------------------------------------ | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------------------------------------------- |
| account_id        | Convercus accountId                                          | character varying           | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| coupon_id         | Convercus couponId                                           | character varying           | coupon            | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| description       | Coupon booking text or coupon title.                         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| interaction_id    | Accesspoint used to communicate with the Convercus API (…)   | character varying           | interaction_point | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| partner_name      | Name of the partner.                                         | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| points            | Quantitative value of points.                                | integer                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| redeem_time       | Redemption time of coupon.                                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| store_name        | Store name.                                                  | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| subtitle          | Subtitle being displayed on the coupons.                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| title             | Title being displayed on the coupon.                         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| name              | Technical name of coupon.                                    | text                        |                   |                    |                |                |          | NULL          |       | NULL                                           |
| usage_type        | Coupon type: REWARD, MULTIPLIER, DISCOUNT, EXTRAPOINT, CAMPAIGN | character varying        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | REWARD, MULTIPLIER, DISCOUNT, EXTRAPOINT, CAMPAIGN |
| partner_id        | Convercus partnerId                                          | uuid                        | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| created_at        | Record creation (from `account_coupon`)                      | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| updated_at        | Last record update (from `account_coupon`)                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |
| record_changed_at | Last record update in DWH (from `account_coupon`)            | timestamp without time zone |                   |                    |                |                |          | NULL          |       | NULL                                           |
| id                | Convercus accountCouponId (from `account_coupon`)            | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                                           |

## Notes and caveats

- `coupon_redemption` is a view, not a base table.
- The view is derived from `account_coupon` and enriched through joins to `coupon`, `interaction_point`, `store`, and `partner`.
- The `description` column is a projection equivalent to `COALESCE(c.booking_text, c.coupon_title)`.
- The view includes `name` from `coupon` and `record_changed_at` from `account_coupon`.
