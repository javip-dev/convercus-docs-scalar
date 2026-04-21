# User

The **User** (also referred to as Customer) represents the personal profile data of an individual. Users can be linked to one or more **Accounts** through a **Membership**. While the Account holds loyalty balances, the User contains personal details required for personalization, communication, and compliance.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this page, you will understand:

* What a User is and how it differs from an Account
* Mandatory vs. optional aspects of User data
* Identifier and search options for Users
* How opt-ins and consents are managed
* Dependencies between Users, Accounts, and Memberships
* Lifecycle aspects (registration, deletion, anonymous upgrades)
* Which database tables store User information
* How to manage Users via the Convercus API

***

## What is a User?

A **User** stores personal information such as name, contact details, opt-ins, and custom properties. Unlike an Account, a User does not hold loyalty balances. Instead, the User is connected to an Account via a **Membership**.

This separation allows loyalty programs to:

* Support **anonymous Accounts** (no User linked)
* Enable **multi-user Accounts** (e.g., family sharing)
* Manage **compliance** (e.g., GDPR consent, opt-in tracking)

***

```mermaid
erDiagram
    Account {
        accountId string PK
    }

    User {
        userId string PK
        firstName  string
        lastName string
        emailAddress string
        phoneNumber string
        gender	string
        birthDate date
        street_house_no	string
        zip_code	string
        city string
        countryCode string
        customProperties	jsonb
    }

    Membership {
        membershipId string PK
        accountId string FK
        userId string FK
    }

    Identifier {
        identifierId string PK
        accountId string FK
    }

    Account ||--o{ Membership : "linked via"
    User ||--|| Membership : "connected to"
    Account ||--o{ Identifier : "has one or multiple"
```

Legend: PK = Primary Key      FK = Foreign Key

***

## Mandatory vs. optional data

| Field Group           | Mandatory? | Examples / Notes                                                                |
| --------------------- | ---------- | ------------------------------------------------------------------------------- |
| **Identifiers**       | Optional   | `user_id` (system-generated), external IDs.                                     |
| **Personal details**  | Optional   | Name, gender, birthdate, address, email, phone.                                 |
| **Opt-ins**           | Optional   | Data consent, marketing consents. Tracked per Membership.                       |
| **Custom properties** | Optional   | Program-specific attributes such as interests, internal tags, or segment codes. |

> A User can exist with minimal or no data. Only a Membership links the User to an Account.

***

## Identifiers & search

Users can be identified and searched using multiple attributes:

| Identifier type  | Description                                | Typical usage                 |
| ---------------- | ------------------------------------------ | ----------------------------- |
| **CARDCODE**     | Physical loyalty card code.                | Scanned at POS.               |
| **APPCODE**      | App-generated identifier.                  | Used in mobile/web channels.  |
| **EXTERNALCODE** | ID from external systems (e.g., CRM, ERP). | Integration with 3rd parties. |
| **ID**           | System-generated unique user ID.           | Primary technical reference.  |

**Search options:**

* Name (first + last name)
* Email address
* Phone number
* Postal address
* Identifier (card code, app code, external ID)

The search UI shows up to **10 results** (5 Users + 5 Accounts unless Users are already linked to those Accounts).

***

## Opt-ins & consent management

Opt-ins are managed per **Membership**, but they reflect the User’s consent status.

| Opt-in type            | Purpose                                            | Notes                    |
| ---------------------- | -------------------------------------------------- | ------------------------ |
| **Data consent**       | Required for storing and processing personal data. | GDPR-relevant.           |
| **Marketing consents** | Permissions to receive marketing communications.   | Controls campaigns.      |
| **App consent**        | Consent to app notifications or advertising.       | Used in mobile channels. |

* Marketing opt-ins can be defined for the program
* Opt-ins are tracked with **timestamps** and **sources** (where the consent was given).
* An **Opt-in history** allows support teams to audit changes over time.

***

## Custom properties

Programs can define additional **Custom Properties** to extend User data. Examples:

* Interests or preferences
* Internal segments
* Loyalty tiers or categories

These are managed in the **Program → Custom Properties** section and can be displayed in User profiles.

***

## User lifecycle

| Lifecycle action     | Description                                                | Impact on Account                                                                                                                     |
| -------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Create User**      | A User is created with minimal details (e.g., only email). | Account may remain anonymous until linked.                                                                                            |
| **Register Account** | Adds a Membership, linking User ↔ Account.                 | Account becomes personalized.                                                                                                         |
| **Delete User**      | Removes the User profile.                                  | If the **owner User** is deleted, the Account is deactivated and balance reset. Co-owners can be removed without closing the Account. |

***

## Dependencies

| Object           | Relationship to User                              | Why it matters                            |
| ---------------- | ------------------------------------------------- | ----------------------------------------- |
| **Account**      | Holds the loyalty balance. Linked via Membership. | Defines balances accessible by the User.  |
| **Membership**   | Connects User ↔ Account and stores opt-ins.       | Ensures compliance and personalization.   |
| **Transactions** | Reference Accounts, not Users.                    | User context inferred through Membership. |
| **Coupons**      | Coupons are assigned at Account level.            | User redeems them indirectly via Account. |

***

## Database tables

| Table / View            | Purpose                                                              | Key fields                                                |
| ----------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| **user**                | Stores user profile details (name, email, birthdate, address, etc.). | `user_id`, personal details, custom properties.           |
| **membership**          | Links user to account and tracks opt-ins.                            | `membership_id`, `user_id`, `account_id`, opt-ins.        |
| **account_user (view)** | Combines account, membership, and user into a single joined view.    | `membership_id`, user data, opt-in flags, account status. |

***

## Managing Users via API

Common actions:

* **Create a User** with minimal or full personal details.
* **Update User** profile fields (e.g., address, email, phone).
* **Link User to an Account** by creating a Membership.
* **Manage opt-ins** at Membership level (marketing, data consent).
* **Search for a User** by identifier, name, or email.

👉 See the [API Reference](https://doc.convercus.io/reference) to explore and test all available **User endpoints**.

***

## Operations & support notes

| Topic                          | Guidance                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Anonymous Accounts**         | A User is not required for an Account to exist. Accounts can remain anonymous until registration.                   |
| **Multiple Users per Account** | Supported through multiple Memberships (e.g., family or shared Accounts).                                           |
| **Deleting Users**             | If the owner User is deleted, the Account is closed and balance reset. Removing a co-owner only detaches that User. |



## Next steps

Continue to **Membership**, which explains the link between User and Account, including registration flows and opt-in tracking.
