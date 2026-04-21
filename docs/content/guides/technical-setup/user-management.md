# Administrator Management

## Purpose of Administrators

Administrators in the SelfService Portal manage the program. Each employee needs specific rights to make changes. These rights are grouped into roles, and one person can have multiple roles. After assigning a role, the user must log in again to activate the new permissions.

The system also has Machine-to-Machine (M2M) users for API access. They appear in the admin module but cannot log in to the SelfService Portal.

***

## Registration with OAuth and Email Verification

OAuth is the standard login method. It uses an email address for authentication and can be combined with an external identity provider. Email verification and optional One-Time Password (OTP) add extra security. This does not apply to M2M users.

***

## Login with OAuth

* **Standard login**: Enter registered email and password.
* **Two-Factor Authentication (2FA)**: Optional. Adds a second step after entering the password. Codes can be received via OTP app (e.g., Google Authenticator), email, SMS, or WebAuthn (e.g., Keycloak). Strongly recommended.

***

## Creating a New Administrator

<Callout icon="📘" theme="info">
  Log in to the SelfService Portal to create and manage Admin users.  
  _(Admin users cannot be created or modified through the User Management API.)_
</Callout>

1. **Invite**: Go to _Administrators_ → **Invite New Administrator**. Fill out the form.
2. **Invitation process**: An email invitation is valid for 4 days. Only the development team can resend it. Program Managers cannot.
   * Check the user profile: if _Last Session_ = _Never_, the invitation was not accepted.
   * After acceptance, password reset emails can be sent anytime via the portal.
   * Applies only to SelfService admins. M2M users are managed differently.
3. **Enter details**: Username, email, optional first/last name, one or more roles (e.g., Customer Care Agent, Marketing Manager) and optionally a partner assignment.
4. **Save**: The user receives rights immediately and can log in.

<Callout icon="📘" theme="info">
  Add a **Partner** assignment if needed: If the administrator should only access a specific partner (a subset of the loyalty program, limited to certain stores), select the corresponding partner here.
</Callout>

## Managing Administrators

* **Lock**: Blocks login. Status changes to _Locked_.
* **Unlock**: Reactivates user. Status changes to _Active_.
* **Reset Password**: Sends reset email.
* **Delete**: Permanently removes the account.

**Note**: M2M users are for automated API access. They cannot use features like password reset by email.

***

## Rights and Roles

Roles define what Admin users can do. Employees may have multiple roles. A new login is required to activate changes.

Each Role can be program-wide or limited to one partner. Partner-specific roles apply only to that partner’s customers, coupons, or news. Functions not permitted are hidden or disabled. Unauthorized actions are always blocked.

| Role                    | Customers               | Coupons         | News            | Admin Mgmt | Program Settings | Partner Info         | Special Rights |
| ----------------------- | ----------------------- | --------------- | --------------- | ---------- | ---------------- | -------------------- | -------------- |
| Program Manager         | ✔ (all/partner)         | ✔ (all/partner) | ✔ (all/partner) | ✔          | ✔                | ✔                    | —              |
| Operator                | ✔ (all/partner)         | ✔ (all/partner) | ✔ (all/partner) | ✘          | ✘                | ✔                    | —              |
| Marketing Manager       | View all / Edit partner | ✔ (all/partner) | ✔ (all/partner) | ✘          | ✘                | ✘                    | —              |
| Partner Setting Manager | ✘                       | ✘               | ✘               | ✘          | ✘                | ✔ (assigned partner) | —              |
| Customer Care Agent     | ✔ (all/partner)         | ✘               | ✘               | ✘          | ✘                | ✘                    | Service only   |
| Care Agent (Delete)     | ✔                       | ✘               | ✘               | ✘          | ✘                | ✘                    | Delete users   |
| Care Agent (Book)       | ✔                       | ✘               | ✘               | ✘          | ✘                | ✘                    | Book receipts  |
| Care Agent (Write)      | ✔                       | ✘               | ✘               | ✘          | ✘                | ✘                    | Lock accounts  |
| Care Agent (Read)       | ✔                       | ✘               | ✘               | ✘          | ✘                | ✘                    | View only      |
| Coupon Approval         | ✘                       | Approve only    | ✘               | ✘          | ✘                | ✘                    | Final approval |
