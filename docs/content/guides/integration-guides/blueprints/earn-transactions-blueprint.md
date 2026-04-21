# Earn Transaction Blueprints

The **Earn Transaction Blueprints** describe the complete process flow for customers to earn loyalty points through transactions in the Convercus platform. This process involves three main actors: the **Customer**, the **Cashier/POS System**, and the **Convercus Platform**, working together to process purchases and allocate loyalty points.

| **Key Concepts**           | **Description**                                                                         |
| -------------------------- | --------------------------------------------------------------------------------------- |
| **Earn transaction**       | A customer purchase that results in loyalty points being added to their account.        |
| **Account identification** | The process of linking a transaction to a specific customer account.                    |
| **Point calculation**      | The mechanism for determining how many points a customer earns based on their purchase. |
| **Transaction validation** | Ensuring the transaction meets all requirements for earning points.                     |



***

## Standard Earn Process

The following diagram illustrates the standard flow for earning points during a customer transaction.

```mermaid
sequenceDiagram
autonumber
   participant C as Customer
   participant POS as Cashier/POS
   participant API as Convercus API

   Note over C,API: I: Account Validation
   C->>POS: Present loyalty card/identifier
   POS->>API: GET /accounts/{identifier}
   API-->>POS: Return account details

   Note over C,API: II: Transaction Processing
   C<<->>POS: Complete purchase transaction

   Note over C,API: III: Earn Points Calculation
   POS->>API: POST /accounts/{accountId}/transactions (EARN)
   API-->>POS: Return transaction confirmation + points earned

   Note over C,API: IV: Transaction Completion
   POS->>C: Display earned points on receipt
```



## Technical Implementation

### Account Identification

#### By Identifier (AppCode/CardCode/ExternalCode/AccountID)

| API Endpoint                     | Link to API-Reference                                                                                                                                   |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GET `/v2/accounts/\{identifier}` | ▶️<Anchor label="See in API-Reference" target="_blank" href="https://doc.convercus.io/reference/getaccountbyidv2usingget">See in API-Reference</Anchor> |



### Earn Transaction API

To process an earn transaction:

| API Endpoint                                  | Link to API-Reference                                                                                                                                    |
| :-------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POST `/v2/accounts/\{accountId}/transactions` | ▶️<Anchor label="See in API-Reference" target="_blank" href="https://doc.convercus.io/reference/addtransactionv2usingpost">See in API-Reference</Anchor> |



***

## Decision Points and Business Rules

### Account Status Validation

```mermaid
flowchart TD
    A[Customer Identified] --> B{Account Status?}
    B -->|ACTIVE| C[Proceed with Transaction]
    B -->|INACTIVE| D[Display Error: Account Inactive]
    B -->|LOCKED| E[Display Error: Account Locked]
    B -->|TERMINATED| F[Display Error: Account Terminated]

    C --> G{Eligible Items?}
    G -->|Yes| H[Calculate Points]
    G -->|No| I[Process without Points]

    H --> J[Create Earn Transaction]
    J --> K[Update Account Balance]
    K --> L[Return Success Response]
```

### Point Calculation Logic

```mermaid
flowchart TD
    A[Line Items Analysis] --> B{Eligible Categories?}
    B -->|Yes| C[Apply Category Rules]
    B -->|No| D[Skip Item]

    C --> E{Promotion Active?}
    E -->|Yes| F[Apply Bonus Multiplier]
    E -->|No| G[Apply Standard Rate]

    F --> H[Calculate Bonus Points]
    G --> I[Calculate Base Points]

    H --> J[Add to Total Points]
    I --> J
    D --> K[Continue Next Item]

    J --> L{More Items?}
    L -->|Yes| K
    L -->|No| M[Finalize Point Total]
```



***

## Error Handling

#### Common Error Scenarios

1. **Account Not Found**

   * Error Code: `ACCOUNT_NOT_FOUND`
   * Action: Prompt for customer search or manual entry

2. **Account Inactive**

   * Error Code: `ACCOUNT_INACTIVE`
   * Action: Display message, offer customer service contact

3. **Transaction Validation Failed**

   * Error Code: `TRANSACTION_VALIDATION_ERROR`
   * Action: Review transaction data, retry if correctable

4. **API Communication Error**
   * Error Code: `API_COMMUNICATION_ERROR`
   * Action: Retry with exponential backoff, fallback to offline mode

#### Error Response Format

```json API-Response
{
  "serviceName": "account-core",
  "errorType": "AccountNotFound",
  "message": "Account 1234567 not found",
  "code": "ACCOUNT_NOT_FOUND"
}
```



***

## Testing Scenarios

#### Functional Testing

1. **Successful Earn Transaction**

   * Customer presents valid card
   * Transaction processed successfully
   * Points earned and balance updated

2. **Customer Search Flow**

   * Customer without card requests points
   * Search by phone/email successful
   * Transaction completed with earned points

3. **Account Status Handling**

   * Test with INACTIVE, LOCKED, and TERMINATED accounts
   * Verify appropriate error messages displayed

4. **Point Calculation Accuracy**
   * Test with various product categories
   * Verify promotional rates applied correctly
   * Check rounding and minimum point thresholds

#### Performance Testing

* **Response Time**: API calls complete within 2 seconds
* **Throughput**: Handle peak transaction volumes
* **Offline Recovery**: Sync transactions when connectivity restored



***

**Need help?** Contact our support team or visit the [API Reference](https://doc.convercus.io/reference/welcome-to-the-convercus-api-reference) for detailed technical specifications.
