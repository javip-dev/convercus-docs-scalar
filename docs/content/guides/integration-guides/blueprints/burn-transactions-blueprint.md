# Burn Transaction Blueprints

The **Burn Transaction Blueprints** describe the complete process flow for customers to redeem loyalty points, use coupons, and apply discounts through the Convercus platform. This process involves three main actors: the **Customer**, the **Cashier/POS System**, and the **Convercus Platform**, working together to process point redemptions and coupon applications during transactions.

| **Key Concepts**           | **Description**                                                                  |
| -------------------------- | -------------------------------------------------------------------------------- |
| **Earn Transaction**       | A customer purchase that results in loyalty points being added to their account  |
| **Account Identification** | The process of linking a transaction to a specific customer account              |
| **Point Calculation**      | The mechanism for determining how many points a customer earns based on purchase |
| **Transaction Validation** | Ensuring the transaction meets all requirements for earning points               |



***

### Standard Burn Process (Pay with Points)

The following diagram illustrates the standard flow for redeeming points during a customer transaction:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Transaction Initiation
    C->>POS: Present loyalty card/identifier


    Note over C,API: Account Validation
    POS->>API: GET /accounts/{identifier}
    API-->>POS: Return account details
    POS->>API: GET /accounts/{accountId}/balance
    API-->>POS: Return current point balance

    Note over C,API: Redemption Request
    C->>POS: Request to pay with points
    POS->>POS: Calculate point value for transaction
    POS->>C: Display points required vs. available
    C->>POS: Confirm point redemption

    Note over C,API: Point Validation & Burn
    POS->>API: POST /accounts/{accountId}/transactions (BURN)
    API->>API: Validate sufficient point balance
    API->>API: Deduct points from account
    API->>API: Calculate remaining transaction amount
    API-->>POS: Return burn confirmation + remaining balance

    Note over C,API: Transaction Completion
    POS->>C: Display points redeemed, savings, remaining balance
```



### Coupon Redemption Process

When a customer has available coupons to redeem:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Coupon Discovery
    POS->>API: GET /v2/accounts/{accountId}/accountcoupons (status: AVAILABLE)
    API-->>POS: Return available coupons list
    POS->>POS: Filter applicable coupons for current transaction
    POS->>C: Display available coupons

    Note over C,API: Coupon Selection
    C->>POS: Select coupon(s) to redeem
    POS->>POS: Calculate discount value
    POS->>C: Show discount amount and final total

    Note over C,API: Coupon Redemption
    C->>POS: Confirm coupon usage
    POS->>API: PATCH /v2/accountcoupons/{accountCouponId}
    API->>API: Validate coupon eligibility
    API->>API: Mark coupon as redeemed
    API->>API: Calculate final discount
    API-->>POS: Return redemption confirmation

    Note over C,API: Final Transaction
    POS->>C: Display final amount with discounts applied
    POS->>API: POST /accounts/{accountId}/transactions (EARN/BURN)
    API-->>POS: Transaction confirmation
```



### Combined Burn Process (Points + Coupons)

For complex transactions involving both point redemption and coupon usage:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Account Setup
    POS->>API: GET /accounts/{accountId}/balance
    POS->>API: GET /accounts/{accountId}/coupons
    API-->>POS: Return balance and available coupons

    Note over C,API: Multi-Redemption Flow
    C->>POS: Select coupons and point amount
    POS->>POS: Calculate combined discounts
    POS->>C: Display total savings breakdown

    Note over C,API: Sequential Redemption
    POS->>API: PATCH /v2/accountcoupons/{accountCouponId}
    API-->>POS: Coupon redemption confirmed

    POS->>API: POST /accounts/{accountId}/transactions (BURN)
    API-->>POS: Point burn confirmed

    POS->>API: POST /accounts/{accountId}/transactions (EARN)
    API-->>POS: Earn transaction (if applicable)

    Note over C,API: Final Confirmation
    POS->>C: Display complete transaction summary
```



### Redemption for Reward Process (Points + Coupons)

When a customer redeems points in a reward shop:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Rewardshop
    participant API as Convercus API

    Note over C,API: Transaction Initiation
    C->>POS: Log in to customer profile

    Note over C,API: Account Validation
    POS->>API: GET /accounts/{identifier}
    API-->>POS: Return account details
    POS->>API: GET /accounts/{accountId}/balance
    API-->>POS: Return current point balance

    Note over C,API: Redemption Request
    C->>POS: Request to redeem points for reward
    POS->>POS: Calculate point value for transaction
    POS->>C: Display points required vs. available
    C->>POS: Confirm point redemption

    Note over C,API: Point Validation & Burn
    POS->>API: POST /accounts/{accountId}/bookings (BURN)
    API->>API: Validate sufficient point balance
    API->>API: Deduct points from account
    API-->>POS: Return burn confirmation + remaining balance

    Note over C,API: Transaction Completion
    POS->>C: Display points redeemed, remaining balance
```



## Technical Implementation

### Point Balance Check

Before allowing burn transactions, check available balance:

```curl API-Call
curl --location --request GET '{{api_url}}/accounts/{{accountId}}/balance' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}'
```
```Text API-Response
{
  "lockedPoints": 120,
  "points": 150
}
```

### Burn Transaction API

To process a burn transaction (pay with points):

```curl API-Call
curl --location --request POST '{{api_url}}/accounts/{{accountId}}/transactions' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "transactionType": "BURN",
  "receiptId": "RCP-2024-001235",
  "pointsToRedeem": 500,
  "monetaryValue": 5.00,
  "currency": "EUR",
  "transactionDate": "2024-01-15T14:35:00Z",
  "paymentMethod": "POINTS",
  "description": "Pay with points - Partial payment"
}'
```
```Text API-Response
{
  "transactionId": "550e8400-e29b-11d4-a716-446655440000",
  "accountId": "7d123457-bfa1-4a83-8213-123456789763",
  "transactionType": "BURN",
  "status": "COMPLETED",
  "pointsRedeemed": 500,
  "monetaryValue": 5.0,
  "newBalance": {
    "points": 546,
    "lockedPoints": 0
  },
  "receiptId": "RCP-2024-001235",
  "processedAt": "2024-01-15T14:35:15Z"
}
```

### Available Coupons API

Retrieve customer's available coupons:

```curl API-Call
curl --location --request GET '{{api_url}}/v2/accounts/{{accountId}}/accountcoupons?status=AVAILABLE' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}'
```
```json API-Response
[
  {
    "accountCouponId": "string",
    "accountId": "string",
    "activation": {
      "activatable": false,
      "activated": true,
      "lastActivationDate": "string"
    },
    "assignationType": "DYNAMIC",
    "couponId": "string",
    "couponStatus": "ACTIVE",
    "couponValue": 100,
    "customProperties": [
      {
        "name": "string",
        "value": "string"
      }
    ],
    "externalCode": {
      "type": "ENDPOINT",
      "value": "string"
    },
    "externalReference": "string",
    "i18nFields": {
      "de": {
        "title": "Titel"
      },
      "en": {
        "title": "Title"
      }
    },
    "images": [
      {
        "id": "string",
        "name": "unicorn.jpg",
        "path": "https://image-repository/34565345-unicorn.jpg",
        "tags": [
          "de",
          "400x400"
        ]
      }
    ],
    "maxRedeemCount": 0,
    "maxRedeemCountGlobal": 0,
    "name": "string",
    "payload": {
      "de": {
        "var1": "var1_de_value",
        "var2": "var2_de_value",
        "var3": "var3_de_value"
      },
      "en": {
        "var1": "var1_en_value",
        "var2": "var2_en_value",
        "var3": "var3_en_value"
      },
    },
    "pointsOfRedemption": [
      {
        "unitType": "INTERACTIONPOINT",
        "value": "string"
      }
    ],
    "productCondition": {
      "brandCodes": [
        "string"
      ],
      "maxTransactionRevenue": 0,
      "minTransactionRevenue": 0,
      "productGroupIds": [
        "string"
      ],
      "productIds": [
        "string"
      ],
      "productSubGroupIds": [
        "string"
      ]
    },
    "redeemActions": [
      {
        "actionType": "DISCOUNTACTION",
        "value": "1000"
      }
    ],
    "redeemCount": 0,
    "redeemCountGlobal": 0,
    "redeemable": true,
    "stateLevel": "string",
    "usageType": "CAMPAIGN",
    "validFrom": "string",
    "validTo": "string"
  }
]
```

### Coupon Redemption API

Redeem a specific coupon:

```curl API-Call
curl --location --request PATCH '{{api_url}}/v2/accountcoupons/{{accountCouponId}}' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "receiptId": "RCP-2024-001235",
  "transactionAmount": 45.99,
  "redemptionDate": "2024-01-15T14:35:00Z",
  "lineItems": [
    {
      "sku": "ITEM001",
      "quantity": 1,
      "unitPrice": 45.99
    }
  ]
}'
```
```json API-Response
{
  "redemptionId": "RED-550e8400-e29b-11d4",
  "couponId": "CPN-123456789",
  "accountId": "7d123457-bfa1-4a83-8213-123456789763",
  "status": "REDEEMED",
  "discountAmount": 10.0,
  "discountType": "ABSOLUTE",
  "redemptionDate": "2024-01-15T14:35:15Z",
  "receiptId": "RCP-2024-001235"
}
```

### Points Redemption for Reward API

Redeem points in a reward shop:

```curl API-Call
curl --location --request POST '{{api_url}}/accounts/{{accountId}}/bookings' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "bookingTime": "2019-02-18T13:45:23.000Z",
  "bookingType": "BURNBOOKING",
  "bookingTypeCode": "RWD",
  "partnerId": "550e8400-e29b-11d4-a716-446655440000",
  "points": 100,
  "reason": "Reward redemption",
  "referenceId": "550e8400-e29b-11d4-a716-446655440000",
  "storeId": "550e8400-e29b-11d4-a716-446655440000",
  "valueTime": "2019-02-18T13:45:23.000Z"
}'
```
```Text API-Response
202
```



***

## Decision Points and Business Rules

<Accordion title="Point Redemption Validation" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Burn Request] --> B{Sufficient Points?}
      B -->|Yes| C[Calculate Monetary Value]
      B -->|No| D[Display Error: Insufficient Points]

      C --> E{Account Active?}
      E -->|Yes| F[Process Burn Transaction]
      E -->|No| G[Display Error: Account Inactive]

      F --> H{Minimum Redemption Met?}
      H -->|Yes| I[Deduct Points]
      H -->|No| J[Display Error: Below Minimum]

      I --> K[Update Balance]
      K --> L[Return Success Response]
  ```
</Accordion>

<Accordion title="Coupon Eligibility Check" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Coupon Selected] --> B{Coupon Valid?}
      B -->|Yes| C{Within Date Range?}
      B -->|No| D[Display Error: Invalid Coupon]

      C -->|Yes| E{Usage Limit Available?}
      C -->|No| F[Display Error: Expired Coupon]

      E -->|Yes| G{Meets Minimum Purchase?}
      E -->|No| H[Display Error: Usage Limit Exceeded]

      G -->|Yes| I{Applicable Items in Cart?}
      G -->|No| J[Display Error: Minimum Not Met]

      I -->|Yes| K[Apply Coupon Discount]
      I -->|No| L[Display Error: No Applicable Items]

      K --> M[Mark Coupon as Redeemed]
  ```
</Accordion>

<Accordion title="Combined Redemption Logic" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Transaction with Points & Coupons] --> B[Apply Coupons First]
      B --> C[Calculate Discounted Amount]
      C --> D{Points Available for Remaining?}

      D -->|Yes| E[Calculate Point Redemption]
      D -->|No| F[Show Partial Point Options]

      E --> G[Process All Redemptions]
      F --> H{Customer Accepts Partial?}

      H -->|Yes| I[Process Partial Redemption]
      H -->|No| J[Cancel Point Redemption]

      G --> K[Complete Transaction]
      I --> K
      J --> L[Process Coupon-Only Transaction]
  ```
</Accordion>



***

## Error Handling

#### Common Error Scenarios

1. **Insufficient Points**
   * Error Code: `INSUFFICIENT_POINTS`
   * Action: Display available balance, offer partial redemption

2. **Coupon Not Available**
   * Error Code: `COUPON_NOT_AVAILABLE`
   * Action: Refresh coupon list, show alternative coupons

3. **Coupon Expired**
   * Error Code: `COUPON_EXPIRED`
   * Action: Remove from selection, show valid coupons

4. **Minimum Redemption Not Met**
   * Error Code: `BELOW_MINIMUM_REDEMPTION`
   * Action: Display minimum required, suggest alternatives

5. **Account Locked for Redemptions**
   * Error Code: `ACCOUNT_REDEMPTION_LOCKED`
   * Action: Contact customer service message

#### Error Response Format

```json API-Response
{
  "errorType": "InsufficientPoints",
  "code": "INSUFFICIENT_POINTS",
  "message": "Account has insufficient points for this redemption",
  "serviceName": "transaction-service",
  "details": [
    {
      "availablePoints": 350,
      "requestedPoints": 500,
      "shortfall": 150
    }
  ]
}
```



***

## Integration Points

### POS System Integration

* **Point Balance Display**: Show available points before redemption
* **Coupon Management**: Display and select applicable coupons
* **Discount Calculation**: Real-time calculation of savings
* **Payment Integration**: Handle partial payments with points
* **Receipt Updates**: Show redemption details and remaining balances

### Commerce Platform Integration

* **Inventory Adjustments**: Handle discounted item pricing
* **Financial Reconciliation**: Track point redemption values
* **Promotional Tracking**: Monitor coupon usage and effectiveness
* **Customer Analytics**: Track redemption patterns and preferences



***

## Testing Scenarios

#### Functional Testing

1. **Successful Point Redemption**
   * Customer has sufficient points
   * Points redeemed successfully
   * Balance updated correctly
   * Receipt shows redemption details

2. **Partial Point Redemption**
   * Customer uses points for partial payment
   * Remaining amount charged to other payment method
   * Transaction completed successfully

3. **Coupon Application**
   * Valid coupon applied to eligible items
   * Discount calculated correctly
   * Coupon marked as redeemed

4. **Combined Redemptions**
   * Multiple coupons and points used together
   * Correct order of discount application
   * Final amount calculated accurately

5. **Insufficient Points Handling**
   * Error displayed when points insufficient
   * Alternative options presented
   * Graceful degradation to other payment methods

#### Performance Testing

* **Balance Check Speed**: Point balance retrieved within 1 second
* **Coupon Loading**: Available coupons loaded within 2 seconds
* **Redemption Processing**: Complete redemption within 3 seconds

#### Edge Case Testing

* **Expired Coupons**: Proper handling of expired coupon attempts
* **Account Status Changes**: Mid-transaction account status changes
* **Concurrent Redemptions**: Multiple simultaneous redemption attempts
* **Network Failures**: Offline mode and recovery procedures



***

**Need help?** Contact our support team or visit the [API Reference](https://doc.convercus.io/reference/getting-started#/) for detailed technical specifications.
