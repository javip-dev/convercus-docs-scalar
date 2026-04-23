# DWH Tables: Push and Engagement

This page documents push-token, push-notification, push-target, and tracking-event reporting objects in the `convercus-analytics` warehouse.

## What this domain covers

Push and engagement objects support analysis of device tokens, push permissions, notification execution, target delivery, and tracked client interactions. `push_token` is exposed by Reporting API endpoints. `push_notification`, `push_target`, and `tracking_event` are client-useful engagement read models but are not all exposed as v4 report endpoint families.

## Reporting objects in this domain

- `push_token`: Device-token rows linked to account, user, and partner context.
- `account_push_permissions` (view): Latest push-token row per account.
- `push_notification`: Push-notification execution rows.
- `push_target`: Push target delivery rows.
- `tracking_event`: Engagement tracking events.

## Tables

## `push_token`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus pushTokenId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| lang | Token language | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| timezone | Token timezone | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| device_token | Unique device token | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| account_id | Convercus accountId | uuid | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_id | Convercus userId | uuid | user | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| partner_id | Convercus partnerId | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| active | Whether the token is active | boolean | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

## Views

## `account_push_permissions`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| account_id | Convercus accountId from the latest push-token row | uuid | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| lang | Latest token language | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| timezone | Latest token timezone | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| user_id | Convercus userId | uuid | user | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| partner_id | Convercus partnerId | uuid | partner | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| active | Whether the latest token is active | boolean | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Token creation timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| updated_at | Latest token update timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |

***

## `push_notification`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus pushNotificationId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| resource_id | Source resource identifier | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| resource_type | Source resource type | NotificationResourceType | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| status | Notification status | NotificationStatus | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| target_type | Target type | TargetType | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| data | Additional notification data | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| message | Localized notification message payload | jsonb | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| job_started_at | Notification job start timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| job_finished_at | Notification job finish timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| send_at | Scheduled or actual send timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🟢 | NULL |
| messages_total_count | Total messages count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| messages_success_count | Successful messages count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| messages_fail_count | Failed messages count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| devices | Device count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| push_opened | Push-opened count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| targets_count | Target count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

***

## `push_target`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus pushTargetId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| notification_id | Push notification identifier | character varying | push_notification | id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| target_id | Target identifier | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| topics | Topic delivery payload | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| devices | Device count | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| message_payload | Message payload sent to the target | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| status | Target delivery status | TargetStatus | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| error | Target error type | TargetErrorType | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| sent_at | Sent timestamp | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

***

## `tracking_event`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus trackingEventId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| interaction_id | Interaction point used by the tracked action | character varying | interaction_point | interaction_id | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| resource_id | Tracked resource identifier | character varying | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| event_type | Tracking event type | EventTypeEnum | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| browser | Browser name | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| browser_version | Browser version | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| os | Operating system | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| os_version | Operating system version | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| device_type | Device type | DeviceTypeEnum | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| country | Country | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| referer | Referrer | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| opened_from | Open source context | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| consent_granted | Consent flag or value captured with the event | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| notification_id | Related push notification identifier | character varying | push_notification | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |

## Notes and caveats

- `account_push_permissions` is a view over `push_token` that selects the latest row per account by `updated_at`.
