# No-Earn Transaction Blueprints

The **No-Earn Transaction Integration Blueprint** describes the complete process flow for handling customer transactions that do not result in loyalty point earning. This guide covers scenarios where customers complete purchases but are excluded from point accumulation due to various business rules, product restrictions, account limitations, or promotional conditions within the Convercus platform.

| Key Concepts                | Description                                                                |
| --------------------------- | -------------------------------------------------------------------------- |
| **No-Earn Transaction**     | A completed purchase that does not result in loyalty points being awarded. |
| **Exclusion Rules**         | Business logic that determines when transactions should not earn points.   |
| **Category Exclusions**     | Product categories that are ineligible for point earning.                  |
| **Account Restrictions**    | Customer account conditions that prevent point earning.                    |
| **Transaction Tracking**    | Recording transaction data for analytics without point allocation.         |
| **Compliance Requirements** | Regulatory or business policy restrictions on point earning.               |



## Business Scenarios for No-Earn Transactions

| Scenario                    | Description                                  | Business Reason               | Example                                          |
| --------------------------- | -------------------------------------------- | ----------------------------- | ------------------------------------------------ |
| **Excluded Products**       | Certain product categories don't earn points | Legal/regulatory restrictions | Gift cards, tobacco, alcohol, lottery tickets    |
| **Account Status**          | Customer account prevents earning            | Account management policies   | Suspended, terminated, or fraud-flagged accounts |
| **Geographic Restrictions** | Location-based earning limitations           | Regional compliance           | Transactions in restricted jurisdictions         |
| **Channel Exclusions**      | Specific channels don't earn points          | Business strategy             | Employee purchases, wholesale transactions       |
| **Promotional Periods**     | Temporary earning suspension                 | Campaign management           | Double-point promotions with earning caps        |
| **Minimum Thresholds**      | Purchase amount below earning minimum        | Program economics             | Transactions under $5 threshold                  |
| **Return/Exchange**         | Reverse transactions                         | Accounting accuracy           | Product returns, order modifications             |
| **Payment Method**          | Certain payment types excluded               | Financial partnerships        | Corporate credit cards, vouchers                 |



## Process Flows

### Standard No-Earn Transaction Flow

The complete process for handling transactions that don't earn points:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API
    participant SYS as Business Systems

    Note over C,SYS: Transaction Initiation
    C->>POS: Complete purchase transaction
    POS->>POS: Calculate total amount and line items
    C->>POS: Present loyalty card/identifier (optional)

    Note over C,SYS: Account Identification (if card presented)
    alt Customer Identified
        POS->>API: GET /accounts/by-identifier/{identifier}
        API-->>POS: Return account details and status
        POS->>POS: Check account eligibility for earning

    else Customer Not Identified
        POS->>POS: Process as anonymous transaction
    end

    Note over C,SYS: Earning Eligibility Assessment
    POS->>POS: Evaluate product categories for exclusions
    POS->>POS: Check transaction type and channel restrictions
    POS->>POS: Validate minimum purchase requirements

    alt Transaction Qualifies for Points
        POS->>API: POST /accounts/{accountId}/transactions (EARN)
        API-->>POS: Return point earning confirmation
        Note right of API: Standard earn process

    else Transaction Does Not Qualify
        Note over C,SYS: No-Earn Transaction Processing
        POS->>API: POST /transactions (NO_EARN)
        API->>API: Record transaction for analytics
        API->>API: Update customer purchase history
        API->>API: Track exclusion reasons
        API-->>POS: Return no-earn confirmation
    end

    Note over C,SYS: Transaction Completion
    POS->>C: Complete payment processing
    POS->>C: Print receipt with appropriate messaging
    POS->>SYS: Send transaction data to business systems

    Note over C,SYS: Customer Communication
    alt Customer Identified and Education Enabled
        POS->>C: Explain why points were not earned
        POS->>C: Provide information about earning opportunities
    end
```



### Account Status Restriction Flow

When customer accounts have restrictions that prevent earning:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API
    participant CS as Customer Service

    Note over C,CS: Restricted Account Transaction
    C->>POS: Present loyalty card for transaction
    POS->>API: GET /accounts/by-identifier/{identifier}
    API-->>POS: Return account with restricted status

    POS->>POS: Evaluate account restrictions

    alt Account Suspended
        POS->>C: Display account suspension message
        POS->>C: Provide customer service contact information

    else Account Terminated
        POS->>C: Display account termination message
        POS->>C: Offer new registration if appropriate

    else Account Fraud Flag
        POS->>CS: Alert customer service system
        POS->>C: Request additional verification

    else Account Inactive
        POS->>C: Offer account reactivation process
    end

    Note over C,CS: Transaction Processing Decision
    C->>POS: Choose to proceed or cancel transaction

    alt Customer Proceeds
        POS->>API: POST /transactions (NO_EARN)
        API->>API: Log restricted account transaction
        API-->>POS: Confirm no-earn processing
        POS->>C: Complete transaction without points

    else Customer Cancels
        POS->>POS: Cancel transaction
        POS->>API: Log cancellation reason
    end
```



### Product Category Exclusion Flow

Handling transactions with excluded product categories:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Mixed Category Transaction
    C->>POS: Purchase mixed items (some excluded)
    POS->>POS: Categorize line items
    POS->>POS: Identify excluded categories

    POS->>API: GET /program/earning-rules
    API-->>POS: Return category exclusion rules

    POS->>POS: Calculate eligible vs excluded amounts

    alt Partial Earning Transaction
        Note over C,API: Some items earn points
        POS->>API: POST /accounts/{accountId}/transactions (PARTIAL_EARN)
        API->>API: Calculate points for eligible items only
        API->>API: Record excluded items separately
        API-->>POS: Return partial earning confirmation

        POS->>C: Display breakdown of earning vs non-earning items

    else Fully Excluded Transaction
        Note over C,API: No items earn points
        POS->>API: POST /transactions (NO_EARN)
        API->>API: Record full exclusion transaction
        API-->>POS: Return no-earn confirmation

        POS->>C: Explain exclusion reasons
    end

    Note over C,API: Receipt and Education
    POS->>C: Print detailed receipt showing earning breakdown
    POS->>C: Provide information about eligible categories
```



## Technical Implementation

### No-Earn Transaction API

Record a transaction that doesn't earn points:

```curl API-Call
curl --location --request POST '{{api_url}}/transactions' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "transactionType": "NO_EARN",
  "receiptId": "RCP-2024-001236",
  "totalAmount": 25.99,
  "currency": "EUR",
  "transactionDate": "2024-01-15T14:40:00Z",
  "accountId": "550e8400-e29b-11d4-a716-446655440000",
  "noEarnReasons": [
    "EXCLUDED_CATEGORY",
    "MINIMUM_THRESHOLD_NOT_MET"
  ],
  "lineItems": [
    {
      "sku": "GIFT-CARD-001",
      "description": "€20 Gift Card",
      "quantity": 1,
      "unitPrice": 20.00,
      "totalPrice": 20.00,
      "category": "GIFT_CARDS",
      "earningEligible": false,
      "exclusionReason": "EXCLUDED_CATEGORY"
    },
    {
      "sku": "BAG-001",
      "description": "Shopping Bag",
      "quantity": 1,
      "unitPrice": 5.99,
      "totalPrice": 5.99,
      "category": "ACCESSORIES",
      "earningEligible": false,
      "exclusionReason": "MINIMUM_THRESHOLD_NOT_MET"
    }
  ],
  "paymentMethods": [
    {
      "type": "CREDIT_CARD",
      "amount": 25.99
    }
  ]
}'
```
```json API-Response
{
  "transactionId": "txn-no-earn-550e8400-e29b",
  "transactionType": "NO_EARN",
  "status": "COMPLETED",
  "receiptId": "RCP-2024-001236",
  "totalAmount": 25.99,
  "pointsEarned": 0,
  "accountId": "550e8400-e29b-11d4-a716-446655440000",
  "noEarnReasons": ["EXCLUDED_CATEGORY", "MINIMUM_THRESHOLD_NOT_MET"],
  "processedAt": "2024-01-15T14:40:15Z",
  "eligibilityBreakdown": {
    "totalAmount": 25.99,
    "eligibleAmount": 0.0,
    "excludedAmount": 25.99,
    "excludedItems": [
      {
        "sku": "GIFT-CARD-001",
        "amount": 20.0,
        "reason": "EXCLUDED_CATEGORY"
      },
      {
        "sku": "BAG-001",
        "amount": 5.99,
        "reason": "MINIMUM_THRESHOLD_NOT_MET"
      }
    ]
  }
}
```



### Partial Earning Transaction API

For mixed transactions where some items earn points:

```curl API-Call
curl --location --request POST '{{api_url}}/accounts/{{accountId}}/transactions' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "transactionType": "PARTIAL_EARN",
  "receiptId": "RCP-2024-001237",
  "totalAmount": 45.99,
  "currency": "EUR",
  "transactionDate": "2024-01-15T14:45:00Z",
  "lineItems": [
    {
      "sku": "CLOTHING-001",
      "description": "T-Shirt",
      "quantity": 1,
      "unitPrice": 25.00,
      "totalPrice": 25.00,
      "category": "CLOTHING",
      "earningEligible": true
    },
    {
      "sku": "GIFT-CARD-002",
      "description": "€20 Gift Card",
      "quantity": 1,
      "unitPrice": 20.00,
      "totalPrice": 20.00,
      "category": "GIFT_CARDS",
      "earningEligible": false,
      "exclusionReason": "EXCLUDED_CATEGORY"
    }
  ]
}'
```



### Account Earning Eligibility Check API

Verify if an account can earn points:

```curl API-Call
curl --location --request GET '{{api_url}}/accounts/{{accountId}}/earning-eligibility' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}'
```
```json API-Response
{
  "accountId": "550e8400-e29b-11d4-a716-446655440000",
  "earningEligible": false,
  "eligibilityStatus": "ACCOUNT_SUSPENDED",
  "restrictions": [
    {
      "type": "ACCOUNT_STATUS",
      "reason": "Account temporarily suspended due to policy violation",
      "effectiveDate": "2024-01-10T00:00:00Z",
      "expiryDate": "2024-02-10T00:00:00Z",
      "contactInfo": "customer-service@example.com"
    }
  ]
}
```



### Program Earning Rules API

Get current earning rules and exclusions:

```curl API-Call
curl --location --request GET '{{api_url}}/programs/{{programId}}/earning-rules' \
--header 'Authorization: {{jwt_token}}'
```
```json API-Response
{
  "programId": "PGR-A",
  "earningRules": {
    "baseRate": 1.0,
    "minimumTransaction": 5.0,
    "excludedCategories": ["GIFT_CARDS", "TOBACCO", "ALCOHOL", "LOTTERY", "GOVERNMENT_FEES"],
    "excludedPaymentMethods": ["EMPLOYEE_DISCOUNT", "CORPORATE_CARD"],
    "channelRestrictions": [
      {
        "channel": "WHOLESALE",
        "earningAllowed": false
      }
    ],
    "geographicRestrictions": [
      {
        "region": "RESTRICTED_ZONE_A",
        "earningAllowed": false
      }
    ]
  }
}
```



***

## Decision Points and Business Rules

<Accordion title="Transaction Earning Eligibility" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Transaction Started] --> B{Customer Identified?}
      B -->|No| C[Process Anonymous Transaction]
      B -->|Yes| D[Check Account Status]

      D --> E{Account Active?}
      E -->|No| F[Record No-Earn with Account Restriction]
      E -->|Yes| G[Evaluate Product Categories]

      G --> H{Any Eligible Items?}
      H -->|No| I[Record No-Earn Transaction]
      H -->|Yes| J{All Items Eligible?}

      J -->|Yes| K[Process Standard Earn Transaction]
      J -->|No| L[Process Partial Earn Transaction]

      C --> M{Transaction Amount > Minimum?}
      M -->|No| N[Record No-Earn Due to Minimum]
      M -->|Yes| O[Record Anonymous No-Earn Transaction]

      F --> P[Complete Transaction without Points]
      I --> P
      L --> Q[Complete Partial Earn Transaction]
      K --> R[Complete Standard Earn Transaction]
      N --> P
      O --> P

      P --> S[Generate No-Earn Receipt]
      Q --> T[Generate Partial-Earn Receipt]
      R --> U[Generate Standard Receipt]
  ```
</Accordion>

<Accordion title="Account Status Validation" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Check Account Status] --> B{Account Status?}
      B -->|ACTIVE| C[Allow Earning]
      B -->|SUSPENDED| D[Block Earning - Show Suspension Message]
      B -->|TERMINATED| E[Block Earning - Offer New Registration]
      B -->|FRAUD_FLAG| F[Block Earning - Require Verification]
      B -->|INACTIVE| G[Block Earning - Offer Reactivation]

      D --> H[Record Suspension Reason]
      E --> I[Record Termination Reason]
      F --> J[Alert Fraud Prevention Team]
      G --> K[Record Inactivity Reason]

      C --> L[Proceed with Eligibility Check]
      H --> M[Complete No-Earn Transaction]
      I --> M
      J --> M
      K --> M
  ```
</Accordion>

<Accordion title="Category Exclusion Logic" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Analyze Line Items] --> B[Get Program Exclusion Rules]
      B --> C{For Each Line Item}

      C --> D{Category Excluded?}
      D -->|Yes| E[Mark Item as Non-Earning]
      D -->|No| F{Payment Method Excluded?}

      F -->|Yes| G[Mark Item as Non-Earning]
      F -->|No| H{Geographic Restriction?}

      H -->|Yes| I[Mark Item as Non-Earning]
      H -->|No| J{Channel Restriction?}

      J -->|Yes| K[Mark Item as Non-Earning]
      J -->|No| L[Mark Item as Earning Eligible]

      E --> M{More Items?}
      G --> M
      I --> M
      K --> M
      L --> M

      M -->|Yes| C
      M -->|No| N[Calculate Earning Summary]

      N --> O{Any Earning Items?}
      O -->|Yes| P[Process Partial/Full Earn]
      O -->|No| Q[Process No-Earn Transaction]
  ```
</Accordion>



***

## Error Handling

#### **Common Error Scenarios**

1. **Account Not Found**
   * Error Code: `ACCOUNT_NOT_FOUND`
   * Action: Process as anonymous transaction, offer registration

2. **Invalid Transaction Data**
   * Error Code: `INVALID_TRANSACTION_DATA`
   * Action: Validate and correct data, retry submission

3. **System Unavailable**
   * Error Code: `SYSTEM_UNAVAILABLE`
   * Action: Process offline, sync when system recovers

4. **Category Mapping Error**
   * Error Code: `CATEGORY_MAPPING_ERROR`
   * Action: Use default exclusion rules, log for review

#### **Error Response Format**

```json API-Response
{
  "errorType": "CategoryMappingError",
  "code": "CATEGORY_MAPPING_ERROR",
  "message": "Unable to determine earning eligibility for product category",
  "serviceName": "transaction-service",
  "details": [
    {
      "sku": "UNKNOWN-ITEM-001",
      "category": "UNMAPPED_CATEGORY",
      "defaultAction": "EXCLUDE_FROM_EARNING"
    }
  ]
}
```



***

## Integration Points

### POS System Integration

* **Real-time Eligibility**: Check earning eligibility during transaction
* **Category Management**: Maintain up-to-date exclusion rules
* **Receipt Customization**: Display earning breakdown and explanations
* **Staff Training**: Educate cashiers on no-earn scenarios
* **Customer Education**: Provide clear messaging about earning rules

### Business Intelligence Integration

* **Transaction Analytics**: Track no-earn transaction patterns
* **Category Performance**: Monitor excluded category impact
* **Customer Behavior**: Analyze customer response to restrictions
* **Compliance Reporting**: Generate regulatory compliance reports

### Customer Service Integration

* **Account Management**: Tools for managing earning restrictions
* **Exception Handling**: Process manual overrides when appropriate
* **Customer Communication**: Templates for explaining earning rules
* **Dispute Resolution**: Handle customer complaints about no-earning



***

## Testing Scenarios

#### **Functional Testing**

1. **Category Exclusion Testing**
   * Purchase excluded items only
   * Mixed cart with eligible and excluded items
   * Edge cases with new or unmapped categories

2. **Account Restriction Testing**
   * Suspended account transactions
   * Terminated account scenarios
   * Fraud-flagged account handling

3. **Business Rule Testing**
   * Minimum threshold enforcement
   * Geographic restriction validation
   * Channel-specific rule application

#### **Integration Testing**

* **POS Integration**: Real-time eligibility checking
* **Receipt Generation**: Proper messaging for no-earn scenarios
* **Analytics Integration**: Accurate tracking and reporting
* **Customer Service**: Exception handling workflows



***

**Need help?** Contact our support team or visit the [API Reference](https://doc.convercus.io/update/reference#/) for detailed technical specifications.
