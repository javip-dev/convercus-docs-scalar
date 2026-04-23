# DWH Tables: Status and Scoring

This page documents status-level configuration tables and analytics-schema scoring support objects in the `convercus-analytics` warehouse.

## What this domain covers

Status-level tables describe the configured loyalty tiers and how tier evaluation is represented in reporting. Scoring objects live in the `analytics` schema and support RFM and segment reporting; they are not public-schema tenant tables.

## Reporting objects in this domain

- `status_level_set`: Status-level set configuration.
- `status_level`: Individual status-level configuration rows.
- `analytics.scoring_rfm`: RFM scoring rows by account.
- `analytics.segment_name`: Segment labels and score-range metadata.

## Tables

## `status_level_set`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus statusLevelSetId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| status | Status-level set status | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| metric_configuration | Metric configuration for the status-level set | jsonb | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| username | Last modified by | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

***

## `status_level`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | Convercus statusLevelId | uuid | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| label | Status-level label | text | | | 🔴 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| needed_state_points | Points needed for the status level | numeric | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| retaining_period | Period a user can stay in a level before re-check | text | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| collection_period | Period whose points are considered for status evaluation | numeric | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| status_level_set_id | Status-level set identifier | character varying | status_level_set | id | 🔴 | 🟢 | 🟢 | NULL | 🔴 | NULL |
| next_level_id | Next status-level identifier | text | status_level | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| created_at | Record creation | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| updated_at | Last record update | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | NULL | 🟢 | NULL |
| record_changed_at | Last record update in DWH | timestamp without time zone | | | 🔴 | 🔴 | 🟢 | now() | 🟢 | NULL |

***

## `analytics.scoring_rfm`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | RFM score row identifier | integer | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| account_id | Convercus accountId | character varying | account | id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| monetary_value | Monetary value used for RFM scoring | numeric | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| analysis_window | Analysis window used for scoring | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| segment_id | Segment identifier | integer | analytics.segment_name | segment_id | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| analysis_timestamp | Timestamp when scoring was calculated | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| recency | Most recent activity timestamp used for recency | timestamp without time zone | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| recency_since_days | Days since recent activity | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| frecuency | Frequency value used by the scoring procedure | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| recency_score | Recency score | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| frecuency_score | Frequency score | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| monetary_value_score | Monetary value score | integer | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |

***

## `analytics.segment_name`

| Column Name | Column Description | Data Type | Foreign Key Table | Foreign Key Column | Is Primary Key | Is Foreign Key | Not NULL | Default Value | Index | Enum Value |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| segment_id | Segment identifier | smallint | | | 🟢 | 🔴 | 🟢 | NULL | 🔴 | NULL |
| segment_name | Segment name | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| activity | Segment activity label | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| actionable_tip | Suggested action for the segment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| recency_score_values | Recency score values represented by the segment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| frecuency_score_values | Frequency score values represented by the segment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |
| monetary_score_values | Monetary score values represented by the segment | character varying | | | 🔴 | 🔴 | 🔴 | NULL | 🔴 | NULL |

## Notes and caveats

- `analytics.scoring_rfm` and `analytics.segment_name` live in the `analytics` schema.
- The column names `frecuency` and `frecuency_score_values` reflect the current warehouse spelling.
