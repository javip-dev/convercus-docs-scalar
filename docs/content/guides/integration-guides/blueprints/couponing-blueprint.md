# Couponing blueprints

The **Couponing Integration Blueprint** describes the complete lifecycle management of digital coupons within the Convercus platform. This guide covers coupon creation, assignment, validation, redemption, and management processes across different customer touchpoints including POS systems, mobile applications, and online channels.

## Key Concepts

* **Coupon Template**: Master coupon configuration defining discount rules, validity, and conditions
* **Account Coupon**: Instance of a coupon assigned to a specific customer account
* **Coupon Types**: Different discount mechanisms (percentage, fixed amount, free item, BOGO)
* **Usage Types**: INCENTIVE (promotional) vs REWARD (earned through loyalty actions)
* **Validation Rules**: Conditions that must be met for coupon eligibility and redemption
* **Redemption Tracking**: Monitoring coupon usage and preventing abuse



### Coupon Assignment Flow

The process of assigning coupons to customer accounts based on triggers and eligibility:

```mermaid
sequenceDiagram
    participant SYS as System/Campaign
    participant API as Convercus API
    participant CRM as CRM System
    participant CUST as Customer

    Note over SYS,CUST: Automatic Coupon Assignment
    SYS->>API: Trigger coupon assignment (campaign/behavior)
    API->>API: Evaluate eligibility rules
    API->>API: Check account status and history

    alt Customer Eligible
        API->>API: Create account coupon instance
        API->>API: Set expiry date and usage limits
        API->>API: Update customer coupon inventory
        API-->>SYS: Return assignment confirmation

        Note over SYS,CUST: Customer Notification
        API->>CRM: Send coupon notification trigger
        CRM->>CUST: Email/SMS/Push notification
        CUST-->>CRM: Acknowledge receipt (optional)

    else Customer Not Eligible
        API-->>SYS: Return eligibility failure reason
        SYS->>SYS: Log ineligible assignment attempt
    end

    Note over SYS,CUST: Manual Assignment (Customer Service)
    SYS->>API: Manual coupon assignment request
    API->>API: Override eligibility checks (if authorized)
    API->>API: Create account coupon with manual flag
    API-->>SYS: Return manual assignment confirmation
```



### Coupon Discovery and Display Flow

How customers discover and view their available coupons:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API
    participant APP as Mobile App

    Note over C,APP: Customer Views Coupons
    C->>POS: Present loyalty card/identifier
    POS->>API: GET /v2/accounts/{accountId}/accountcoupons?status=AVAILABLE
    API->>API: Filter coupons by validity and status
    API->>API: Apply location-based filtering (if applicable)
    API-->>POS: Return available coupons list

    POS->>POS: Display coupons with details and expiry
    POS->>C: Show applicable coupons for current transaction

    Note over C,APP: Mobile App Integration
    APP->>API: GET /v2/accounts/{accountId}/accountcoupons
    API->>API: Return complete coupon inventory
    API-->>APP: Include expired and redeemed for history

    APP->>APP: Categorize coupons by status and expiry
    APP->>C: Display organized coupon wallet

    Note over C,APP: Coupon Detail View
    C->>APP: Select specific coupon for details
    APP->>API: GET /v2/accountcoupons/{accountCouponId}
    API-->>APP: Return detailed coupon information
    APP->>C: Show terms, conditions, and barcode/QR
```



### Coupon Validation and Eligibility Check Flow

Real-time validation during transaction processing:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API

    Note over C,API: Coupon Selection for Use
    C->>POS: Select coupon for redemption
    POS->>API: POST /accounts/{accountId}/coupons/{couponId}/validate

    Note over C,API: Comprehensive Validation
    API->>API: Check coupon status (AVAILABLE)
    API->>API: Validate current date vs validity period
    API->>API: Check usage count vs limits
    API->>API: Validate minimum purchase requirements
    API->>API: Check applicable products in transaction
    API->>API: Verify location/channel restrictions

    alt Coupon Valid
        API->>API: Calculate discount amount
        API->>API: Apply maximum discount limits
        API-->>POS: Return validation success + discount details

        POS->>C: Display discount preview
        C->>POS: Confirm coupon usage

    else Coupon Invalid
        API-->>POS: Return validation failure + reason
        POS->>C: Display error message with explanation

        alt Suggest Alternatives
            API->>API: Find similar applicable coupons
            API-->>POS: Return alternative coupon suggestions
            POS->>C: Offer alternative coupons
        end
    end
```



### Coupon Redemption Flow

Complete redemption process during transaction completion:

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as Cashier/POS
    participant API as Convercus API
    participant COM as Commerce Platform

    Note over C,COM: Pre-Redemption Validation
    POS->>API: POST /accounts/{accountId}/coupons/{couponId}/preview-redemption
    API->>API: Calculate final discount amount
    API->>API: Validate transaction eligibility
    API-->>POS: Return redemption preview

    POS->>C: Show final discount and transaction total
    C->>POS: Confirm transaction and coupon usage

    Note over C,COM: Actual Redemption
    POS->>API: POST /accounts/{accountId}/coupons/{couponId}/redeem
    API->>API: Mark coupon as redeemed
    API->>API: Update redemption count
    API->>API: Create redemption record
    API->>API: Calculate loyalty points impact (if applicable)
    API-->>POS: Return redemption confirmation

    Note over C,COM: Transaction Completion
    POS->>COM: Send transaction data with coupon details
    COM->>COM: Process payment with discount applied
    COM-->>POS: Return payment confirmation

    POS->>C: Print receipt with coupon savings details
    POS->>API: POST /accounts/{accountId}/transactions (EARN, if applicable)
    API-->>POS: Process any residual point earning

    Note over C,COM: Post-Redemption
    API->>API: Trigger follow-up campaigns (if configured)
    API->>API: Update customer behavior tracking
```



## Technical Implementation

### Available Coupons API

Retrieve customer's available coupons:

```curl API-Call
curl --location --request GET '{{api_url}}/v2/accounts/{{accountId}}/accountcoupons?status=AVAILABLE' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'id-type: {{idType}}'
```
```json API-Response
{
  "coupons": [
    {
      "accountCouponId": "ac-550e8400-e29b-11d4",
      "couponId": "CPN-WELCOME10",
      "title": "Welcome 10% Discount",
      "description": "Get 10% off your next purchase",
      "discountType": "PERCENTAGE",
      "discountValue": 10,
      "status": "AVAILABLE",
      "validFrom": "2024-01-15T00:00:00Z",
      "validTo": "2024-02-15T23:59:59Z",
      "redeemCount": 0,
      "maxRedeemCount": 1,
      "minimumPurchase": 25.0,
      "applicableCategories": ["CLOTHING", "ACCESSORIES"],
      "i18nFields": {
        "en": {
          "title": "Welcome 10% Discount",
          "description": "Get 10% off your next purchase"
        }
      }
    }
  ]
}
```

### Coupon Validation API

Validate coupon eligibility before redemption:

```curl API-Call
curl --location --request PATCH '{{api_url}}/v2/accountcoupons/{{accountCouponId}}/preview' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "transactionAmount": 45.99,
  "lineItems": [
    {
      "sku": "ITEM001",
      "category": "CLOTHING",
      "quantity": 1,
      "unitPrice": 25.99
    },
    {
      "sku": "ITEM002",
      "category": "ACCESSORIES",
      "quantity": 1,
      "unitPrice": 20.00
    }
  ]
}'
```
```json API-Response
{
  "valid": true,
  "discountAmount": 4.6,
  "applicableAmount": 45.99,
  "validationDetails": {
    "statusCheck": "PASSED",
    "dateValidation": "PASSED",
    "usageLimitCheck": "PASSED",
    "minimumPurchaseCheck": "PASSED",
    "productEligibilityCheck": "PASSED"
  },
  "finalTransactionAmount": 41.39
}
```

### Coupon Redemption API

Redeem a validated coupon:

```curl API-Call
curl --location --request PATCH '{{api_url}}/v2/accountcoupons/{{accountCouponId}}' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "transactionId": "TXN-2024-001235",
  "receiptId": "RCP-2024-001235",
  "transactionAmount": 45.99,
  "discountAmount": 4.60,
  "redemptionDate": "2024-01-15T14:35:00Z",
  "lineItems": [
    {
      "sku": "ITEM001",
      "category": "CLOTHING",
      "quantity": 1,
      "unitPrice": 25.99,
      "discountApplied": 2.60
    },
    {
      "sku": "ITEM002",
      "category": "ACCESSORIES",
      "quantity": 1,
      "unitPrice": 20.00,
      "discountApplied": 2.00
    }
  ]
}'
```
```json API-Response
{
  "redemptionId": "RED-550e8400-e29b-11d4",
  "accountCouponId": "ac-550e8400-e29b-11d4",
  "status": "REDEEMED",
  "discountAmount": 4.6,
  "redemptionDate": "2024-01-15T14:35:15Z",
  "transactionId": "TXN-2024-001235",
  "updatedRedeemCount": 1,
  "couponStatus": "EXPIRED"
}
```

### Coupon Assignment API

Assign coupons to customer accounts:

```curl API-Call
curl --location --request POST '{{api_url}}/accounts/{{accountId}}/coupons' \
--header 'Authorization: {{jwt_token}}' \
--header 'interaction-id: {{interactionId}}' \
--header 'Content-Type: application/json' \
--data-raw '{
  "couponId": "CPN-BIRTHDAY20",
  "assignmentReason": "BIRTHDAY_CAMPAIGN",
  "customExpiryDate": "2024-02-15T23:59:59Z",
  "personalizedDiscount": 20,
  "assignmentMetadata": {
    "campaignId": "BIRTHDAY2024",
    "triggerDate": "2024-01-15"
  }
}'
```



## Decision Points and Business Rules

<Accordion title="Coupon Eligibility Validation" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Coupon Selection] --> B{Coupon Exists?}
      B -->|No| C[Coupon Not Found Error]
      B -->|Yes| D{Account Has Coupon?}

      D -->|No| E[Coupon Not Assigned Error]
      D -->|Yes| F{Coupon Status AVAILABLE?}

      F -->|No| G[Coupon Already Used/Expired Error]
      F -->|Yes| H{Within Validity Dates?}

      H -->|No| I[Coupon Expired Error]
      H -->|Yes| J{Usage Limit Available?}

      J -->|No| K[Usage Limit Exceeded Error]
      J -->|Yes| L{Minimum Purchase Met?}

      L -->|No| M[Minimum Purchase Error]
      L -->|Yes| N{Applicable Products in Cart?}

      N -->|No| O[No Applicable Items Error]
      N -->|Yes| P{Location/Channel Valid?}

      P -->|No| Q[Location Restriction Error]
      P -->|Yes| R[Coupon Valid - Calculate Discount]
  ```
</Accordion>

<Accordion title="Discount Calculation Logic" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Calculate Discount] --> B{Discount Type?}

      B -->|PERCENTAGE| C[Apply Percentage to Eligible Amount]
      B -->|FIXED_AMOUNT| D[Apply Fixed Discount Value]
      B -->|FREE_ITEM| E[Identify Free Item Rules]
      B -->|BOGO| F[Apply Buy-One-Get-One Logic]

      C --> G{Maximum Discount Limit?}
      D --> G
      E --> H[Remove Lowest Priced Eligible Item]
      F --> I[Apply BOGO Discount Rules]

      G -->|Yes| J[Cap at Maximum Amount]
      G -->|No| K[Use Calculated Amount]

      H --> L[Calculate Free Item Value]
      I --> M[Calculate BOGO Savings]

      J --> N[Final Discount Amount]
      K --> N
      L --> N
      M --> N

      N --> O{Discount > Transaction Amount?}
      O -->|Yes| P[Cap at Transaction Total]
      O -->|No| Q[Apply Calculated Discount]
  ```
</Accordion>

<Accordion title="Coupon Stacking Rules" icon="fa-info-circle">
  ```mermaid
  flowchart TD
      A[Multiple Coupons Selected] --> B{Stacking Allowed?}
      B -->|No| C[Select Single Best Coupon]
      B -->|Yes| D[Order Coupons by Priority]

      C --> E[Calculate Single Discount]
      D --> F[Apply First Coupon]

      F --> G{Remaining Amount > 0?}
      G -->|No| H[Stop Processing]
      G -->|Yes| I{Next Coupon Applicable?}

      I -->|Yes| J[Apply Next Coupon to Remaining]
      I -->|No| K[Skip Coupon]

      J --> L{More Coupons?}
      K --> L

      L -->|Yes| G
      L -->|No| M[Calculate Total Discount]

      M --> N[Validate Maximum Total Discount]
      N --> O[Return Final Discount Amount]
  ```
</Accordion>



## Coupon Types and Use Cases

### Coupon Type Specifications

| Coupon Type       | Description                           | Use Case                             | Example                          |
| ----------------- | ------------------------------------- | ------------------------------------ | -------------------------------- |
| **PERCENTAGE**    | Percentage discount on eligible items | General promotions, member discounts | 10% off entire purchase          |
| **FIXED_AMOUNT**  | Fixed monetary discount               | Welcome offers, loyalty rewards      | $5 off purchase over $25         |
| **FREE_ITEM**     | Free product with conditions          | Product sampling, cross-selling      | Free coffee with pastry purchase |
| **BOGO**          | Buy-One-Get-One offers                | Inventory clearance, volume sales    | Buy 2 shoes, get 3rd pair free   |
| **FREE_SHIPPING** | Waive shipping costs                  | E-commerce promotions                | Free shipping on orders over $50 |
| **CASHBACK**      | Points or money back                  | Loyalty retention programs           | Earn 5% back as points           |

### Assignment Triggers

```mermaid
flowchart LR
    A[Trigger Events] --> B[Welcome Series]
    A --> C[Purchase Behavior]
    A --> D[Birthday/Anniversary]
    A --> E[Loyalty Milestones]
    A --> F[Inactivity Re-engagement]
    A --> G[Seasonal Campaigns]

    B --> B1[Registration Completion]
    B --> B2[First Purchase]
    B --> B3[App Download]

    C --> C1[Category Purchase]
    C --> C2[Spending Threshold]
    C --> C3[Frequency Milestone]

    D --> D1[Birthday Month]
    D --> D2[Membership Anniversary]

    E --> E1[Points Milestone]
    E --> E2[Status Level Achievement]
    E --> E3[Review/Referral]

    F --> F1[No Purchase in X Days]
    F --> F2[App Abandonment]

    G --> G1[Holiday Promotions]
    G --> G2[Seasonal Sales]
    G --> G3[Clearance Events]
```



## Error Handling

#### **Common Error Scenarios**

1. **Coupon Not Found**
   * Error Code: `COUPON_NOT_FOUND`
   * Action: Verify coupon ID, check assignment status

2. **Coupon Already Redeemed**
   * Error Code: `COUPON_ALREADY_REDEEMED`
   * Action: Display redemption history, suggest alternatives

3. **Coupon Expired**
   * Error Code: `COUPON_EXPIRED`
   * Action: Show expiry date, offer similar active coupons

4. **Minimum Purchase Not Met**
   * Error Code: `MINIMUM_PURCHASE_NOT_MET`
   * Action: Display required amount, suggest additional items

5. **No Applicable Items**
   * Error Code: `NO_APPLICABLE_ITEMS`
   * Action: Show eligible products, filter by category

6. **Usage Limit Exceeded**
   * Error Code: `USAGE_LIMIT_EXCEEDED`
   * Action: Explain usage policy, offer alternative coupons

#### **Error Response Format**

```json
{
  "errorType": "CouponExpired",
  "code": "COUPON_EXPIRED",
  "message": "This coupon has expired and can no longer be used",
  "serviceName": "coupon-service",
  "details": [
    {
      "couponId": "CPN-WELCOME10",
      "expiredDate": "2024-01-14T23:59:59Z",
      "alternativeCoupons": [
        {
          "couponId": "CPN-COMEBACK15",
          "title": "15% Comeback Offer"
        }
      ]
    }
  ]
}
```



## Integration Points

#### **POS System Integration**

* **Coupon Discovery**: Display available coupons during transaction
* **Real-time Validation**: Instant eligibility checking
* **Discount Application**: Seamless discount calculation and application
* **Receipt Integration**: Show coupon savings and terms
* **Offline Mode**: Handle coupon redemptions when API unavailable

#### **Mobile App Integration**

* **Digital Wallet**: Store and organize customer coupons
* **Push Notifications**: Alert customers about new coupons and expiry
* **Barcode/QR Code**: Generate scannable codes for in-store redemption
* **Location-based**: Show relevant coupons based on customer location
* **Social Sharing**: Allow customers to share (where permitted)

#### **E-commerce Integration**

* **Shopping Cart**: Apply coupons during checkout process
* **Coupon Codes**: Support manual coupon code entry
* **Auto-application**: Suggest and apply best available coupons
* **Personalization**: Display targeted coupons based on browsing/purchase history

#### **CRM and Marketing Integration**

* **Campaign Management**: Automate coupon assignment based on campaigns
* **Customer Segmentation**: Target specific customer groups
* **A/B Testing**: Test different coupon offers and measure effectiveness
* **Analytics Integration**: Track coupon performance and ROI



## Testing Scenarios

#### **Functional Testing**

1. **Coupon Assignment**
   * Automated assignment via campaign triggers
   * Manual assignment by customer service
   * Bulk assignment for promotional campaigns
   * Assignment validation and error handling

2. **Coupon Validation**
   * All validation rules (date, usage, minimum purchase, products)
   * Edge cases (exact minimum amounts, boundary conditions)
   * Multiple validation failures and error prioritization
   * Performance under high validation volumes

3. **Coupon Redemption**
   * Single coupon redemption process
   * Multiple coupon stacking scenarios
   * Partial redemptions and remainder handling
   * Redemption reversal and cancellation

4. **Coupon Expiry Handling**
   * Expiry date validation and enforcement
   * Grace period handling (if configured)
   * Expired coupon cleanup and archival
   * Customer notification of upcoming expiries

#### **Performance Testing**

* **Validation Speed**: Real-time validation within 500ms
* **Redemption Processing**: Complete redemption within 2 seconds
* **High Volume**: Handle peak promotional periods
* **Concurrent Usage**: Multiple simultaneous redemptions per customer

#### **Security Testing**

* **Coupon Fraud Prevention**: Validate against duplicate redemptions
* **Access Control**: Ensure customers can only access their coupons
* **Audit Trail**: Complete logging of all coupon activities
* **Data Integrity**: Prevent manipulation of coupon values or expiry



***

**Need help?** Contact our support team or visit the [API Reference](https://doc.convercus.io/reference/getting-started#/) for detailed technical specifications.
