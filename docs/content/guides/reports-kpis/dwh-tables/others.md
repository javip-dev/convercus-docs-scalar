# DWH Tables: Shared Reference Models

This page documents the shared reporting dimensions used across the `convercus-analytics` warehouse. These objects provide the reference data that other reporting families join against for membership, partner, store, interaction-point, and user context.

## What this domain covers

These tables are not a miscellaneous bucket. They are the shared reference models that stabilize reporting across loyalty, coupon, and transaction projections.

## Reporting objects in this domain

- `membership`: Links accounts and users with role and opt-in context.
- `partner`: Partner reference data used across reporting projections.
- `store`: Store reference data for reporting dimensions.
- `interaction_point`: Interaction and channel reference data.
- `user`: User profile data projected into reporting.

## Tables

## `membership`

| Column Name        | Column Description                                         | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ------------------ | ---------------------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                 | Convercus membershipId                                     | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| created_at         | Record creation.                                           | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| interaction_id     | Accesspoint used to communicate with the Convercus API (…) | character varying           | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| last_event_type    | Most recent type of event for the membership.              | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| account_id         | Convercus accountId                                        | uuid                        | account           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| user_id            | Convercus userId                                           | uuid                        | user              | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| member_role        | Role of the member in the membership.                      | membership_member_role_enum |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| partner_newsletter | Status of the partner newsletter.                          | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| program_newsletter | Status of the program newsletter.                          | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| data_consent       | User consent for data sharing.                             | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| updated_at         | Last record update.                                        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| allowed_opt_ins    | Allowed opt-ins for this membership.                       | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| declined_opt_ins   | Declined opt-ins for this membership.                      | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| partner_id         | Convercus partnerId                                        | text                        | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🟢    | NULL       |
| terminated         | Membership termination flag.                               | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at  | Last record update in DWH.                                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `partner`

| Column Name        | Column Description                              | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value                   |
| ------------------ | ----------------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------------------------- |
| id                 | Convercus partnerId                             | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                         |
| partner_name       | Name of the partner being presented.            | text                        |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL                         |
| status             | Status of the partner.                          | partner_status_enum         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                         |
| partner_type_label | Type of partner. (STANDARD, NETWORK, AFFILIATE) | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | STANDARD, NETWORK, AFFILIATE |
| partner_type_name  | Type of the partner name.                       | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                         |
| network_partner_id | Convercus partnerId of Network-Partner          | text                        | partner           | id                 | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                         |
| created_at         | Record creation.                                | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                         |
| updated_at         | Last record update.                             | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                         |
| record_changed_at  | Last record update in DWH.                      | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                         |
| custom_properties  | Custom properties for a partner.                | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                         |

***

## `store`

| Column Name             | Column Description                      | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------------- | --------------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                      | Convercus storeId                       | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| partner_id              | Convercus partnerId                     | uuid                        | partner           | id                 | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| store_name              | Name of the store                       | text                        |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🔴    | NULL       |
| created_at              | Record creation.                        | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| updated_at              | Last record update.                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| external_reference_code | External reference code for this store. | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| city                    | City                                    | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| country_code            | Country code                            | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| house_no                | House number                            | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| street                  | Street                                  | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| zip_code                | ZIP code                                | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| latitude                | Latitude                                | numeric                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| longitude               | Longitude                               | numeric                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| status                  | Operational status                      | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| vat_id                  | VAT identifier                          | text                        |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| custom_properties       | Custom store properties                 | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at       | Last record update in DWH               | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |

***

## `interaction_point`

| Column Name        | Column Description                               | Data Type                                 | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value              |
| ------------------ | ------------------------------------------------ | ----------------------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ----------------------- |
| id                 | Convercus interactionPointId                     | text                                      |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🔴    | NULL                    |
| name               | Display name of the interaction point.           | character varying                         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                    |
| interaction_id     | Accesspoint ID used for API communication        | character varying                         | interaction_point | interaction_id     | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                    |
| business_unit_id   | Program / Partner / Store identifier             | character varying                         |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                    |
| type               | Type of interaction point (cashier, app, online) | interaction_point_type_enum               |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | CASHIER, APP, ONLINE    |
| status             | Status of the interaction point                  | text                                      |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                    |
| created_at         | Record creation.                                 | timestamp without time zone               |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                    |
| updated_at         | Last record update.                              | timestamp without time zone               |                   |                    | 🔴             | 🔴             | 🟢       | NULL          | 🟢    | NULL                    |
| business_unit_type | Entity type (PROGRAM, PARTNER, STORE)            | interaction_point_business_unit_type_enum |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | PROGRAM, PARTNER, STORE |
| last_event_type    | Most recent type of event                        | text                                      |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL                    |
| record_changed_at  | Last record update in DWH                        | timestamp without time zone               |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL                    |

***

## `user`

| Column Name       | Column Description              | Data Type                   | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| ----------------- | ------------------------------- | --------------------------- | ----------------- | ------------------ | -------------- | -------------- | -------- | ------------- | ----- | ---------- |
| id                | Convercus userId                | uuid                        |                   |                    | 🟢             | 🔴             | 🟢       | NULL          | 🟢    | NULL       |
| email_address     | Email address of the user.      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| given_name        | First name                      | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| family_name       | Family name                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| street_house_no   | Street and house number         | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| zip_code          | ZIP code                        | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| city              | City                            | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| country_code      | Country code                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| gender_code       | Gender code                     | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| birth_date        | Date of birth                   | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| created_at        | Record creation                 | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| updated_at        | Last update                     | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| anonymized        | Whether the user is anonymized. | boolean                     |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| custom_properties | Custom user properties          | jsonb                       |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| last_event_type   | Most recent event               | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
| record_changed_at | Last record update in DWH       | timestamp without time zone |                   |                    | 🔴             | 🔴             | 🟢       | now()         | 🟢    | NULL       |
| phone             | Phone number                    | character varying           |                   |                    | 🔴             | 🔴             | 🔴       | NULL          | 🔴    | NULL       |
