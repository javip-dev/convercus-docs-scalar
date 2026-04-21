# DWH Table Overview

Here is a list of the most important tables of the loyalty platform. Some internal tables are currently not documented.

# account

Stores account records including status information and the latest lifecycle event.

***

# account_balance

Provides calculated loyalty point balances per account, including locked and total points.

***

# account_booking

Stores loyalty point bookings with metadata and links to related transactions or coupons per account.
Remark: for a transaction which triggers the application of a Multiplier or extra point coupon booking, you have two lines. The booking for earning regular points linked to the transaction and the booking for the extra points linked to the coupon and the transaction.

***

# account_coupon

Contains coupons assigned to accounts, including validity, visibility and redemption limits.

***

# account_coupon_activations

Tracks currently active accountCoupon activations without storing historical deactivation records. Coupon redemption does not trigger deactivation.

***

# account_coupon_assigment

Stores coupon assignments to accounts for campaigncoupons, including validity windows and push‑notification metadata.

# account_identifier

Stores personal identifiers, which are alternative identifications for each account. E.g. Cardcodes or an external System Id.

***

# account_level_booking

Stores level-point bookings, used for determining status levels (e.g. Bronze, Silver, Gold).

***

# account_push_permissions

Contains push‑notification permissions at account and device‑level.

# account_status_level

Stores the current status level for each account including the date the status expires.

***

# account_user (view)

Combines account, membership and user data into a unified view.

***

# coupon

Defines coupon master records, including conditions, content and status.

***

# coupon_batch

Contains batch metadata for mass coupon assignments including variables for personalization.

***

# coupon_history

Tracks historical changes to coupon definitions. (To be Deprecated)

***

# coupon_redemption (view)

Stores coupon redemption events per account with partner, store and point information.

***

# interaction_point

Defines system interaction points such as POS cash registers, Webshop or APP.

***

# membership

Stores the relationship between users and accounts, including opt‑ins.

***

# partner

Stores partner configurations and network‑partner relationships.

***

# promocode_redemption

Stores redemption events for promo‑code coupons.

***

# push_token

Stores device tokens for push notifications associated with an account.

***

# status_level

Defines the available loyalty status levels.

***

# status_level_set

Stores grouped status-level definitions and defines which set of statuses is active.

***

# store

Holds store configurations and metadata.

***

# transaction

Stores purchase transactions including loyalty data, amounts and metadata.
Transactions can be anonymous or linked to a loyalty account. In the latter case, we speak of loyalty transactions and the account_id in this table is populated (account_id is not null).  
If applicable the transaction creates a point booking. These bookings can be found in the account_booking table. Linked tables with more detail information of the transaction are transaction_line_item and transaction_tender_item.

***

# transaction_aggregate_daily

Contains daily aggregation of the transaction table, summing the transaction amount grouping by partner_id, store_id, status, if it is a loyalty transaction as well as transaction type.

***

# transaction_line_item

Stores the individual purchase positions of a transaction including VAT rates and if it is a SALE or RETURN.

***

# transaction_tender_item

Stores all payment method entries for a transaction.

***

# user

Stores user profiles including personal data and custom properties.
