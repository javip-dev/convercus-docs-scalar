
# Account

The Account is the central entity in the Convercus loyalty platform, serving as the foundational element that anchors all loyalty operations and customer interactions. Every loyalty process, from point earning to coupon assignment, connects through the unique `accountId`. Understanding the Account concept is essential for implementing successful loyalty integrations and managing customer relationships within the platform.

> Explore and test endpoints in the **API Reference** → [https://doc.convercus.io/reference](https://doc.convercus.io/reference)

***

## Summary

After reading this concept guide, you will:

* Understand the Account as the central loyalty entity in the Convercus platform
* Learn how Accounts support both anonymous and registered customer experiences
* Explore the multi-channel identification system that enables flexible customer access
* Understand how Accounts integrate with other platform services and key concepts

***

## Account Entity Architecture

The Account entity follows a minimal design philosophy, containing only the essential fields needed for loyalty operations while maintaining flexibility for complex business requirements.

### Core Structure

```json
{
  "id": "550e8400-e29b-11d4-a716-446655440000",
  "program": "Pgr-A",
  "status": "ACTIVE",
  "createdAt": "2019-02-18T13:45:23.000Z"
}
```

**Key characteristics:**

* **Minimal design**: Contains only `id`, `program`, `status`, and `createdAt` fields
* **Anonymous support**: Accounts can exist without user data connection
* **Program-scoped**: Each account belongs to a specific loyalty program
* **Status-controlled**: Account status determines available operations

### Status Management

Account status follows a strict business rule framework:

* **ACTIVE**: Full functionality available for earn/burn processes
* **INACTIVE**: Limited operations, can be reactivated
* **LOCKED**: Fraud prevention state, requires administrative unlock
* **TERMINATED**: End state, cannot be reversed

***

## Multi-Channel Identification System

The Convercus platform supports multiple identifier types to enable flexible customer identification across different channels and touchpoints.

### Identifier Types

* **APPCODE**: Application-specific codes for mobile apps (e.g., A1B2C3D4E5)
* **CARDCODE**: Physical card codes for loyalty cards (e.g., V1W2X3Y4Z5)
* **EXTERNALCODE**: External system identifiers for integration (e.g., 123456780123)
* **ID**: Technical account identifier in UUID format

### Identifier Structure

```json
{
  "identifierId": "a3166c5e-68c2-4a47-88aa-67ce2e4e4f4c",
  "accountId": "b3166c5e-68c2-4a47-88aa-67ce2e4e4f4c",
  "identifierCode": "BLA123456Q",
  "displayCode": "BLA-123-456Q",
  "identifierType": "CARDCODE",
  "identifierStatus": "ACTIVE",
  "program": "p4m",
  "locked": false
}
```

***

## Account-User-Membership Relationship Model

The platform employs a three-entity architecture that separates loyalty mechanics from personal data management.

### Entity Roles

* **Account**: Central loyalty entity managing point balances and loyalty operations
* **User**: Personal data container holding customer information (name, address, etc.)
* **Membership**: Connection object linking accounts to users with consent management

### Relationship Patterns

Most implementations follow a **1:1:1 pattern** (one account, one membership, one user), but the architecture supports **1:N:N relationships** where one account can connect to multiple users through multiple memberships.

**Anonymous Experience**: Accounts can operate without user connections, enabling point collection before customer registration.

**Progressive Registration**: Customers can start with anonymous accounts and later register by creating memberships and user profiles.

***

## Transaction Processing and Balance Management

Accounts serve as the central hub for all transaction processing and point balance calculations.

### Transaction Types

* **EARNTRANSACTION**: Customer earns points from purchases
* **PAYWITHPOINTSTRANSACTION**: Customer redeems points for purchases
* **Preview Mode**: Validate transactions before execution

### Balance Structure

```json
{
  "points": 150,
  "lockedPoints": 120
}
```

**Balance Features:**

* Real-time point calculations
* Locked points for fraud prevention
* Audit trail through booking records
* Cross-service synchronization

***

## Visual Architecture Overview

```mermaid
erDiagram
    ACCOUNT ||--o{ MEMBERSHIP : registers
    ACCOUNT ||--o{ IDENTIFIER : uses
    ACCOUNT ||--o{ BOOKING : receives
    ACCOUNT |o..o{ TRANSACTION : receives
    ACCOUNT ||--o{ ACCOUNTCOUPON : assigned
    MEMBERSHIP }|--|{ USER : contains
    BOOKING |o..|| TRANSACTION : triggered
    ACCOUNTCOUPON ||--|| COUPON : contains
```

***

## Service Integration Patterns

The Account integrates with multiple platform services through well-defined integration patterns.

### Cross-Service Dependencies

**Authentication Service** provides:

* JWT token validation for all account operations
* Security context for account access
* Session management for customer interactions

**User Service** provides:

* Personal data management through memberships
* Customer profile linking and validation
* Multi-user account scenarios

**Program Service** provides:

* Account program validation and configuration
* Business rule enforcement
* Multi-tenancy support

**Transaction Service** provides:

* Financial transaction processing
* Point calculation and balance updates
* Real-time synchronization with account balances

### Integration Flow

1. **Authentication Validation**: JWT token validated by Authentication Service
2. **Program Configuration**: Program validity checked with Program Service
3. **User Profile Linking**: User existence validated through User Service
4. **Account Provisioning**: Account created with cross-service references

***

## Operational Considerations

### Anonymous Account Creation

* Accounts can be created without user data requirements
* Support for progressive customer registration
* Minimal data collection for privacy compliance
* Flexible upgrade path to registered accounts

### Multi-Channel Access

* Technical UUIDs for system operations
* Human-readable codes for customer interaction
* External codes for system integration
* Display formatting for customer-facing interactions

### Performance Optimization

* Minimal account structure reduces data transfer
* Efficient identifier lookup across channels
* Real-time balance calculations with caching
* Cross-service coordination through event patterns

***

## Best Practices

### Account Management

* **Status Validation**: Always verify account status before processing transactions
* **Identifier Uniqueness**: Ensure identifier codes are unique within program scope
* **Balance Consistency**: Implement proper synchronization between account and transaction services
* **Error Handling**: Provide clear error messages for status-related operation failures

### Security Considerations

* **Access Control**: Implement proper authentication for all account operations
* **Data Protection**: Separate loyalty data from personal data through the three-entity model
* **Fraud Prevention**: Use account locking mechanisms for suspicious activities
* **Audit Trails**: Maintain comprehensive booking records for all account activities

***

## Account Architecture Flow

```mermaid
flowchart TD
    A[Customer Interaction] --> B{Account Exists?}
    B -- Yes --> C[Validate Account Status]
    B -- No --> D[Create Anonymous Account]

    C --> E{Status Active?}
    E -- Yes --> F[Process Transaction]
    E -- No --> G[Handle Status Error]

    D --> H[Generate Identifier]
    H --> I[Link to Program]
    I --> F

    F --> J[Update Balance]
    J --> K[Create Booking Record]
    K --> L[Sync Cross-Services]

    classDef account fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000;
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000;
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000;

    class A,F,J,K,L account;
    class D,H,I process;
    class B,C,E decision;
```

### Legend

* **Blue Elements** = Customer-facing operations
* **Purple Elements** = Account creation and setup processes
* **Orange Elements** = Decision points and validation checks
