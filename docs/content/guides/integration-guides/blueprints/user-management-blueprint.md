# User Management Blueprints

The **User Management Integration Blueprint** describes the complete process flows for managing customer profiles, accounts, and user data within the Convercus platform. This guide covers user registration, profile management, account linking, and data synchronization between external systems and the Convercus loyalty platform.

| **Key Concepts**      | **Description**                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Account**           | The central element of the loyalty system with a unique `accountId` that enables point earning and redemption |
| **User**              | Personal data container including name, address, contact information, and preferences                         |
| **Membership**        | The connection between an account and user profile, typically created during registration                     |
| **Identifiers**       | External identification codes (card codes, app codes, external IDs) that link to accounts                     |
| **Registration Flow** | The complete process of creating user profiles and linking them to loyalty accounts                           |



***

### Complete User Registration Flow

The following diagram shows the comprehensive user registration process from initial customer contact to fully activated loyalty account:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API
    participant CRM as CRM System

    Note over C,CRM: User Registration Initiation
    C->>POS: Request to join loyalty program
    POS->>API: Authenticate with JWT token
    API-->>POS: Authentication success

    Note over C,CRM: Customer Data Collection
    POS->>C: Request personal information
    C->>POS: Provide name, email, phone, birthdate
    POS->>POS: Validate required fields and format

    Note over C,CRM: Account Creation
    POS->>API: POST /accounts
    API->>API: Generate unique accountId
    API->>API: Assign card/app identifiers
    API-->>POS: Return account details with identifiers

    Note over C,CRM: User Profile Creation
    POS->>API: POST /users
    API->>API: Validate user data and duplicates
    API->>API: Create user profile
    API-->>POS: Return userId and profile confirmation

    Note over C,CRM: Membership Linking
    POS->>API: POST /memberships
    API->>API: Link account to user profile
    API->>API: Process opt-in preferences
    API->>API: Set initial program benefits
    API-->>POS: Return membership confirmation

    Note over C,CRM: Welcome Process
    POS->>C: Provide card/app access and welcome materials
    POS->>CRM: Sync new customer profile
    CRM-->>POS: Acknowledge profile sync

    Note over C,CRM: Post-Registration
    API->>API: Trigger welcome communications
    API->>API: Apply sign-up bonuses if configured
```



### User Profile Update Flow

For updating existing customer information:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Profile Update Initiation
    C->>POS: Present loyalty card/identifier
    POS->>API: GET /accounts/by-identifier/{identifier}
    API-->>POS: Return account details

    POS->>API: GET /memberships?accountId={accountId}
    API-->>POS: Return membership with userId

    POS->>API: GET /users/{userId}
    API-->>POS: Return current user profile

    Note over C,API: Data Update Process
    POS->>C: Display current profile information
    C->>POS: Provide updated information
    POS->>POS: Validate changes and required fields

    POS->>API: PUT /users/{userId}
    API->>API: Validate update permissions
    API->>API: Update user profile
    API->>API: Log profile change history
    API-->>POS: Return updated profile confirmation

    Note over C,API: Update Confirmation
    POS->>C: Confirm profile changes
    POS->>C: Print updated profile summary if requested
```



### Customer Search and Identification Flow

When customers need to be identified without physical cards:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Customer Identification Need
    C->>POS: Request loyalty benefits (no card present)
    POS->>C: Request identifying information
    C->>POS: Provide phone/email/name

    Note over C,API: Multi-Stage Search Process
    POS->>API: POST /search (searchTerm, type: USER)
    API->>API: Search across user profiles
    API-->>POS: Return matching user profiles

        POS->>POS: Display search results with key details
        POS->>C: Select correct profile from results
        C->>POS: Confirm identity selection

    Note over C,API: Account Retrieval
    POS->>API: GET /memberships?userId={selectedUserId}
    API-->>POS: Return membership with accountId

    POS->>API: GET /accounts/{accountId}
    API-->>POS: Return account details and status

    Note over C,API: Process Continuation
    POS->>POS: Validate account status (ACTIVE)
    POS->>C: Display account balance and available benefits
```



### Request Status Level and Points Balance

The Webshop displays the status level and points balance for a logged-in user:

```mermaid
sequenceDiagram
    participant C as Customer
    participant WS as Webshop
    participant CV as Convercus

    C->>WS: Log in to customer profile

    Note over WS,CV: Request status information
    WS->>CV: GET /accounts/{accountId}/level
    CV-->>WS: Return status information (e.g., Level "Gold")

    Note over WS,CV: Request display of collected points
    WS->>CV: GET /accounts/{accountId}/balance
    CV-->>WS: Return number of collected points
```



### Account Linking/Unlinking Process

For linking existing accounts to user profiles or managing multiple identifiers:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Account Linking Request
    C->>POS: Request to link existing account
    POS->>C: Request both account identifiers
    C->>POS: Provide existing card/ID and new identifier

    Note over C,API: Account Validation
    POS->>API: GET /accounts/by-identifier/{existingId}
    API-->>POS: Return existing account details

    POS->>API: GET /memberships?accountId={accountId}
    API-->>POS: Return membership and user details

    Note over C,API: New Identifier Assignment
    POS->>API: POST /accounts/{accountId}/identifiers
    API->>API: Validate identifier uniqueness
    API->>API: Create new identifier link
    API-->>POS: Return identifier assignment confirmation

    Note over C,API: Confirmation Process
    POS->>C: Display all linked identifiers
    POS->>C: Provide new card/access materials

    alt Account Unlinking Requested
        C->>POS: Request to remove identifier
        POS->>API: DELETE /accounts/{accountId}/identifiers/{identifierId}
        API->>API: Validate unlinking permissions
        API->>API: Remove identifier association
        API-->>POS: Return unlinking confirmation
    end
```



### Account deletion

A user deletes his accounts via the webshop:

```mermaid
sequenceDiagram
    participant C as Customer
    participant WS as Webshop
    participant CV as Convercus

    C->>WS: Initiates deletion via button in app or website

    Note over WS,CV: Request user deletion
    WS->>CV: DELETE /users/{userId}
    CV-->>WS: User is deleted

    Note over WS,CV: Request account deletion
    WS->>CV: DELETE /accounts/{accountId}
    CV-->>WS: Account is deleted
```



## Technical Implementation

### Account Creation API

Create a new loyalty account:

```curl API-Call
curl --location --request POST '{{api_url}}/accounts' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json'
```
```json API-Response
{
  "accountId": "550e8400-e29b-11d4-a716-446655440000",
  "program": "Pgr-A",
  "status": "ACTIVE",
  "createdAt": "2024-01-15T14:30:00Z"
}
```



### User Profile Creation API

Create a new user profile with personal information:

```curl API-Call
curl --location --request POST '{{api_url}}/users' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "firstName": "John",
  "lastName": "Doe",
  "emailAddress": "john.doe@example.com",
  "phoneNumber": "+49123456789",
  "birthDate": "1985-03-15",
  "city": "Munich",
  "countryCode": "DE",
  "customProperties": [
    {
      "key": "preferredLanguage",
      "value": "de"
    }
  ]
}'
```
```json API-Response
{
  "userId": "user-550e8400-e29b-11d4",
  "firstName": "John",
  "lastName": "Doe",
  "emailAddress": "john.doe@example.com",
  "phoneNumber": "+49123456789",
  "status": "ACTIVE",
  "createdAt": "2024-01-15T14:30:15Z"
}
```



### Membership Creation API

Link an account to a user profile:

```curl API-Call
curl --location --request POST '{{api_url}}/memberships' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "accountId": "550e8400-e29b-11d4-a716-446655440000",
  "userId": "user-550e8400-e29b-11d4",
  "registrationDate": "2024-01-15T14:30:00Z",
  "optins": [
    {
      "type": "EMAIL_MARKETING",
      "granted": true,
      "grantedDate": "2024-01-15T14:30:00Z"
    },
    {
      "type": "SMS_NOTIFICATIONS",
      "granted": false
    }
  ]
}'
```



### User Search API

Search for users by various criteria:

```curl API-Call
curl --location --request POST '{{api_url}}/search' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "searchTerm": "john.doe@example.com",
  "type": "USER",
  "limit": 10
}'
```



### User Profile Update API

Update existing user information:

```curl API-Call
curl --location --request PUT '{{api_url}}/users/{{userId}}' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "firstName": "John",
  "lastName": "Smith",
  "emailAddress": "john.smith@example.com",
  "phoneNumber": "+49987654321",
  "city": "Berlin"
}'
```



***

## Decision Points and Business Rules

<Accordion title="User Registration Validation" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Registration Request] --> B{Required Fields Complete?}
      B -->|No| C[Display Missing Fields Error]
      B -->|Yes| D{Email Format Valid?}

      D -->|No| E[Display Email Format Error]
      D -->|Yes| F{Phone Format Valid?}

      F -->|No| G[Display Phone Format Error]
      F -->|Yes| H{Email Already Exists?}

      H -->|Yes| I[Display Duplicate Email Error]
      H -->|No| J{Age Requirement Met?}

      J -->|No| K[Display Age Requirement Error]
      J -->|Yes| L[Create Account and User]

      L --> M[Link via Membership]
      M --> N[Apply Welcome Benefits]
      N --> O[Send Welcome Communications]
  ```
</Accordion>

<Accordion title="Profile Update Authorization" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Update Request] --> B{User Authenticated?}
      B -->|No| C[Require Authentication]
      B -->|Yes| D{Updating Own Profile?}

      D -->|No| E{Admin Permissions?}
      D -->|Yes| F[Validate Field Changes]

      E -->|No| G[Access Denied Error]
      E -->|Yes| F

      F --> H{Critical Fields Changed?}
      H -->|Yes| I[Require Additional Verification]
      H -->|No| J[Process Update]

      I --> K{Verification Successful?}
      K -->|Yes| J
      K -->|No| L[Verification Failed Error]

      J --> M[Update Profile]
      M --> N[Log Change History]
      N --> O[Send Update Confirmation]
  ```
</Accordion>

<Accordion title="Account Linking Validation" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Link Request] --> B{Source Account Exists?}
      B -->|No| C[Account Not Found Error]
      B -->|Yes| D{Target User Exists?}

      D -->|No| E[User Not Found Error]
      D -->|Yes| F{Account Already Linked?}

      F -->|Yes| G[Already Linked Error]
      F -->|No| H{User Has Existing Account?}

      H -->|Yes| I[Display Merge Options]
      H -->|No| J[Create Membership Link]

      I --> K{Merge Approved?}
      K -->|Yes| L[Merge Accounts]
      K -->|No| M[Cancel Linking]

      J --> N[Activate New Membership]
      L --> N
      N --> O[Update All References]
  ```
</Accordion>



***

## Error Handling

#### **Common Error Scenarios**

1. **Duplicate Email Registration**
   * Error Code: `DUPLICATE_EMAIL_ADDRESS`
   * Action: Offer account recovery or profile linking options

2. **Invalid User Data Format**
   * Error Code: `INVALID_USER_DATA_FORMAT`
   * Action: Highlight specific field errors and required formats

3. **Account Linking Conflict**
   * Error Code: `ACCOUNT_LINKING_CONFLICT`
   * Action: Present merge options or alternative solutions

4. **User Not Found During Search**
   * Error Code: `USER_NOT_FOUND`
   * Action: Offer registration or alternative search criteria

5. **Profile Update Permission Denied**
   * Error Code: `PROFILE_UPDATE_DENIED`
   * Action: Require proper authentication or admin approval

#### **Error Response Format**

```json API-Response
{
  "errorType": "DuplicateEmailAddress",
  "code": "DUPLICATE_EMAIL_ADDRESS",
  "message": "A user with this email address already exists",
  "serviceName": "user-service",
  "details": [
    {
      "emailAddress": "john.doe@example.com",
      "existingUserId": "user-abc123",
      "suggestedActions": ["LOGIN", "RECOVER_ACCOUNT", "LINK_PROFILES"]
    }
  ]
}
```



***

## Integration Points

### CRM System Integration

* **Profile Synchronization**: Real-time or batch sync of customer profiles
* **Preference Management**: Sync communication preferences and opt-ins
* **Customer Journey**: Track registration and engagement milestones
* **Data Enrichment**: Enhance profiles with external data sources

### POS System Integration

* **Customer Identification**: Quick lookup by multiple identifiers
* **Profile Display**: Show relevant customer information at point of sale
* **Update Interface**: Simple forms for profile updates during transactions
* **Registration Workflow**: Streamlined in-store registration process

### Mobile App Integration

* **Self-Service Profile**: Customer-managed profile updates
* **Registration Flow**: Mobile-optimized registration experience
* **Account Linking**: Link mobile app to existing accounts
* **Push Notifications**: Profile-based targeted messaging



***

## Testing Scenarios

### Functional Testing

1. **Complete Registration Flow**
   * New customer registration from start to finish
   * Account creation, user profile, and membership linking
   * Welcome benefits and communications triggered

2. **Duplicate Detection**
   * Attempt registration with existing email
   * Proper error handling and suggested actions
   * Account recovery flow if applicable

3. **Profile Updates**
   * Update various profile fields successfully
   * Validation error handling for invalid data
   * Permission checks for different user types

4. **Customer Search**
   * Search by email, phone, and name
   * Handle multiple matches and disambiguation
   * No matches found and registration offering

5. **Account Linking**
   * Link existing account to new identifier
   * Handle conflicts and account merging
   * Validation of linking permissions

### Performance Testing

* **Registration Speed**: Complete flow within 30 seconds
* **Search Response**: Results returned within 2 seconds
* **Profile Updates**: Changes saved within 3 seconds
* **High Volume**: Handle peak registration periods

### Security Testing

* **Data Encryption**: All personal data encrypted in transit and at rest
* **Access Controls**: Proper authorization for profile access and updates
* **Audit Logging**: Complete logs of all profile changes and access
* **Privacy Compliance**: GDPR/privacy regulation compliance verification



***

Need help? Contact our support team or visit the [API Reference](https://doc.convercus.io/reference/getting-started#/) for detailed technical specifications.
