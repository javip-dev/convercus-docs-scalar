# Membership

The **Membership** represents the link between an **Account** and a **User** in Convercus. While an Account can exist anonymously, a Membership is created when a User registers and connects their personal data with an Account. Memberships are essential for enabling personalized loyalty program features, such as opt-ins, targeted marketing, and user-specific benefits.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What a Membership is and why it is needed
* Mandatory vs. optional aspects of Membership data
* Statuses and opt-ins stored in a Membership
* Dependencies between Memberships, Accounts, and Users
* Lifecycle actions (create, update, terminate)
* Which database tables store Membership information
* How to manage Memberships via the Convercus API

***

## What is a Membership?

A **Membership** is created during the registration process. It binds a **User** (personal profile data) to an **Account** (loyalty balance). Without a Membership, an Account remains anonymous, and personalized loyalty features cannot be applied. Memberships also contain **opt-in data** (such as marketing consents) to ensure compliance with data privacy rules.



***

```mermaid
erDiagram
    Account {
        accountId string PK "UUID"
        program string "Program code identifying client"
        status string "Values: ACTIVE, INACTIVE, LOCKED, TERMINATED"
        createdAt datetime "ISO Timestamp UTC Timezone 2019-02-18T13:45:23.000Z"
    }

    User {
        userId string PK
        firstName  string
        lastName string
        emailAddress string
        phoneNumber string
        birthDate date
        city string
        countryCode string
    }

    Membership {
        membershipId string PK
        accountId string FK
        userId string FK
        registrationDate datetime
        optins array
    }

    Identifier {
        identifierId string PK
        accountId string FK
        identifierType string
        value string
    }

    Account ||--o{ Membership : "linked via"
    User ||--|| Membership : "connected to"
    Account ||--o{ Identifier : "has one or multiple"
```

***

## Mandatory vs. optional data

| Field Group           | Mandatory? | Examples / Notes                              |
| --------------------- | ---------- | --------------------------------------------- |
| **Membership ID**     | Mandatory  | Unique identifier of the Membership.          |
| **Account link**      | Mandatory  | Every Membership must be tied to an Account.  |
| **User link**         | Mandatory  | Every Membership must link to a User.         |
| **Status**            | Mandatory  | ACTIVE, INACTIVE, TERMINATED.                 |
| **Opt-ins**           | Optional   | Marketing consent, data consent, app consent. |
| **Custom properties** | Optional   | Program-specific flags or attributes.         |

***

## Status of Memberships

| Status         | Description                                                                        |
| -------------- | ---------------------------------------------------------------------------------- |
| **ACTIVE**     | The Membership is valid, the User is registered and connected to an Account.       |
| **INACTIVE**   | The Membership exists but is not currently active. No personalized benefits apply. |
| **TERMINATED** | The Membership has been deleted or revoked.                                        |

***

## Opt-ins & consent management

Memberships store **opt-in preferences**, which are crucial for GDPR compliance and communication management.

| Opt-in type           | Purpose                                               | Notes                          |
| --------------------- | ----------------------------------------------------- | ------------------------------ |
| **Data consent**      | Legal permission to store and process personal data.  | Mandatory for personalization. |
| **Marketing consent** | Permission to receive marketing communications.       | Controls campaign eligibility. |
| **App consent**       | Consent for mobile push notifications or advertising. | Used in mobile channels.       |

* Each opt-in is tracked with a **timestamp** and **interaction source** (e.g., POS, app, webshop).
* An **opt-in history log** is available for auditing.

***

## Dependencies

| Object      | Relationship to Membership                | Why it matters                              |
| ----------- | ----------------------------------------- | ------------------------------------------- |
| **Account** | Every Membership is linked to an Account. | Defines which balance the User can access.  |
| **User**    | Every Membership is linked to a User.     | Provides personal data and personalization. |
| **Opt-ins** | Stored in the Membership.                 | Controls communication and GDPR compliance. |

***

## Lifecycle scenarios

| Action                   | Description                                                        | Impact                                                     |
| ------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------- |
| **Create Membership**    | Happens during registration, linking User ↔ Account.               | Account becomes personalized, opt-ins are stored.          |
| **Update Membership**    | Opt-ins or linked User details can be changed.                     | Ensures up-to-date consents and personalization.           |
| **Terminate Membership** | Membership is revoked or deleted.                                  | Account reverts to anonymous if no other Users are linked. |
| **Multiple Memberships** | One Account can have multiple Memberships (e.g., family Accounts). | Supports shared balances with different Users.             |

***

## Database tables

| Table / View            | Purpose                                                                                                         | Key fields                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **membership**          | Stores Memberships, linking Users to Accounts via membership_id. Contains user_id, account_id, and opt-in data. | `membership_id`, `user_id`, `account_id`, opt-ins.             |
| **account_user (view)** | Combines Account, Membership, and User data for full overview.                                                  | `membership_id`, User profile fields, opt-ins, account status. |
| **user**                | Stores personal User information, referenced by Membership.                                                     | `user_id`, personal data.                                      |

***

## Managing Memberships via API

Common actions:

* **Get memberships** of an Account → [`GET /accounts/{accountId}/memberships`](https://doc.convercus.io/reference)
* **Create a membership** linking User ↔ Account → [`POST /accounts/{accountId}/memberships`](https://doc.convercus.io/reference)
* **Update opt-ins** for an existing Membership → [`PATCH /accounts/{accountId}/memberships/{membershipId}`](https://doc.convercus.io/reference)
* **Delete a membership** to terminate the link → [`DELETE /accounts/{accountId}/memberships/{membershipId}`](https://doc.convercus.io/reference)

All API calls require OAuth authentication.

***

## Operations & support notes

| Topic                          | Guidance                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------- |
| **Anonymous Accounts**         | Accounts without Memberships are valid but cannot receive personalization.            |
| **Multiple Users per Account** | Supported through multiple Memberships (e.g., family or household Accounts).          |
| **Deleting a Membership**      | If the last Membership of an Account is deleted, the Account becomes anonymous again. |

***

## Analytics & KPIs

Examples of Membership-related KPIs:

* **Registered Accounts** – share of Accounts with at least one Membership.
* **Opt-in rates** – percentage of Memberships with marketing/data consent.
* **User to Account ratio** – number of Memberships per Account (e.g., family sharing).

***

## Next steps

Continue to **Partner**, which explains how Interaction Points are grouped under business entities such as retailers, brands, or store networks.
