# DWH Tables: Content

This page documents content/news reporting objects in the `convercus-analytics` warehouse. The v4 Reporting API exposes both `news-post` and `news-assign`; v3 exposes `news-post`.

## What this domain covers

The Content domain captures news posts and assignment rows used to analyze publication, targeting, and visibility behavior.

## Reporting objects in this domain

- `news_post`: News content rows.
- `news_assign`: Account-level news assignment rows.

## Tables

## `news_post`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus newsPostId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| topic | Notification topic | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| image_path | News image path | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| content | News content | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| title | News title | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| kind | News kind | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | PUBLIC, CAMPAIGN |
| status | News status | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| push_notification | Whether a push notification should be sent | boolean | | | 🔴 | 🔴 | 🔴 | FALSE | 🔴 | NULL |
| push_notification_id | Push notification identifier | character varying | push_notification | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| visible_from | News visible-from timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| visible_until | News visible-until timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| timezone | Timezone for visible dates | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| audience | News audience payload | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| i18n_fields | Localized title and content fields | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| variables | Replacement variables for assignment rendering | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| pinned | Whether the news is pinned | boolean | | | 🔴 | 🔴 | 🔴 | FALSE | 🔴 | NULL |
| display_options | News display options | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_name | Last modified by | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_id | User identifier that created the record | text | user | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| last_event_type | Most recent event type | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| deleted_at | Record deletion timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

***

## `news_assign`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus newsAssignId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| news_id | News item assigned to the account | character varying | news_post | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| account_id | Account receiving the news assignment | character varying | account | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| push_date | Date when the news should be pushed | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| visible_from | Date from which the news becomes visible | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| visible_until | Date until which the news remains visible | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| push_notification | Whether a push notification should be sent | boolean | | | 🔴 | 🔴 | 🔴 | FALSE | 🔴 | NULL |
| push_notification_id | Push notification identifier | character varying | push_notification | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| payload | Additional assignment metadata | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_name | Last modified by | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_id | User identifier that created the record | text | user | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| last_event_type | Most recent event type | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |
