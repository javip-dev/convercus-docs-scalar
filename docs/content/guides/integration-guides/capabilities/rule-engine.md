# Rule Engine

The Rule Engine is the Convercus evaluation service responsible for determining whether a coupon's conditions are satisfied for a given account at a given moment. It is called by the Coupon Service at two points in the coupon flow — visibility check and redemption check — and returns either a pass result or a set of reason codes that explain why eligibility failed. For how those two call sites are integrated into the coupon lifecycle, see [Coupon Service](/guides/usage/capabilities/coupon-service). For the full API surface, see the [Coupon API reference](/coupon).

---

## Core Entities

These are the two objects the rule engine evaluates. Understanding what each one represents is the prerequisite for configuring conditions correctly.

### Condition

A **Condition** is a single, self-contained eligibility test. Every coupon carries an array of them. The rule engine evaluates each condition independently, then combines results to determine an overall pass or fail.

A `Condition` has five required fields:

- `conditionType` — the category of check to perform
- `conditionUsage` — at which evaluation point this condition is active (visibility, redemption, or both)
- `propertyPath` — the runtime value to look up
- `operator` — how to compare the resolved value against the target
- `value` — the threshold or target to compare against

> **All five fields are required.**
> The rule engine marks every field as required. A condition with any field absent will not be evaluated — the engine returns `CONDITION_EVALUATION_ERROR` rather than assuming a default.

### ProductCondition

A **ProductCondition** is a parallel, product-scoped eligibility gate that lives alongside the `conditions` array on a coupon. Where a `Condition` evaluates account-level or transaction-level values using the operator/propertyPath/value model, a `ProductCondition` restricts eligibility to specific product identifiers or revenue bands using a list-match model.

| Field | Type | What it constrains |
|---|---|---|
| `productIds` | `string[]` | Specific product item IDs present in the transaction |
| `productGroupIds` | `string[]` | Product group codes present in the transaction |
| `productSubGroupIds` | `string[]` | Product sub-group codes present in the transaction |
| `brandCodes` | `string[]` | Brand codes present in the transaction |
| `minTransactionRevenue` | `number` | Lower bound on transaction revenue within the qualifying product scope |
| `maxTransactionRevenue` | `number` | Upper bound on transaction revenue within the qualifying product scope |

> **`ProductCondition` is an AND gate with the `conditions` array.**
> If a coupon defines both a `ProductCondition` and a `conditions` array, both must pass. A `ProductCondition` is not a substitute for a `product` condition type — they operate on different axes. A `product` condition in the `conditions` array checks for per-item match using the operator model; `ProductCondition` additionally constrains the revenue range of the qualifying basket.

```mermaid
erDiagram
    Coupon {
        string couponId
        string trigger
    }
    Condition {
        string conditionType
        string conditionUsage
        string propertyPath
        string operator
        string value
    }
    ProductCondition {
        string[] productIds
        string[] productGroupIds
        string[] brandCodes
        number minTransactionRevenue
        number maxTransactionRevenue
    }

    Coupon ||--o{ Condition : "carries"
    Coupon ||--o| ProductCondition : "gated by"
```

---

## The Condition Model

### conditionType

`conditionType` declares the category of the check. It determines which `propertyPath` values are valid and how the `value` field should be interpreted.

| `conditionType` | What it checks | Valid `propertyPath` values |
|---|---|---|
| `effectiveness` | Whether the current date or transaction time falls within a configured window | `system.currentDateTime`, `transaction.transactionTime` |
| `points` | Whether the account's point balance meets a threshold | `account.points` |
| `boolean` | Whether a binary account attribute is true or false | `account.anonymous` |
| `maxRedeem` | Whether a redemption count has reached its ceiling | `account.maxRedeem`, `coupon.maxRedeem`, `promocode.maxRedeem` |
| `statelevel` | Whether the account holds a required status level | `account.stateLevel` |
| `ratinglevel` | Whether the account holds a required rating level | `account.ratingLevel` |
| `programUnit` | Whether the redemption occurs at an allowed interaction point | `coupon.programUnit` |
| `amount` | Whether a transaction revenue value meets a threshold | `transaction.revenue`, `transaction.loyaltyRevenue` |
| `product` | Whether the transaction includes a qualifying product | `product.itemId`, `product.groupCode`, `product.brandCode`, `product.subGroupCode` |

> **`conditionType` and `propertyPath` are coupled — not free-form.**
> Using a `propertyPath` that does not correspond to the declared `conditionType` is a configuration error. For example, setting `conditionType: "points"` with `propertyPath: "account.stateLevel"` will produce `CONDITION_EVALUATION_ERROR` at runtime. Use the table above to match them correctly.

> For the full field-level reference including per-value descriptions, see the [Coupon API reference](/coupon).

### conditionUsage

`conditionUsage` declares at which evaluation point the condition is active. It does not affect how the condition is evaluated — only when.

| `conditionUsage` | Evaluated at visibility check | Evaluated at redemption check |
|---|---|---|
| `VISIBILITY` | Yes | No |
| `REDEEM` | No | Yes |
| `REDEEM_VISIBILITY` | Yes | Yes |

A coupon can carry conditions with different usages. The rule engine filters by usage before evaluating — it only processes conditions relevant to the current call. A coupon with only `VISIBILITY` conditions will always pass at redemption time because no conditions apply to that evaluation point, which may not be the intended behavior.

> **`REDEEM_VISIBILITY` must be set explicitly.**
> If the intent is for a condition to block both display and redemption, set `conditionUsage: "REDEEM_VISIBILITY"`. Setting it to `VISIBILITY` alone means the condition is not evaluated at redemption time — an account that somehow reaches the redeem endpoint will not be blocked by it.

### propertyPath

Each path resolves against a specific upstream system — see the [Coupon API reference](/coupon) for per-path details.

> **Transaction paths are only meaningful in `TRANSACTION`-triggered coupons.**
> Property paths under `transaction.*` and `product.*` are populated from the transaction event payload. For a `MANUAL`-triggered coupon, this context is absent — conditions using those paths will fail with `CONDITION_EVALUATION_ERROR`. Only attach `amount` and `product` condition types to coupons with `trigger: "TRANSACTION"`.

---

## Composing Conditions on a Coupon

A coupon's `conditions` array may contain any number of `Condition` objects. The rule engine evaluates all conditions whose `conditionUsage` matches the current evaluation point. **All matching conditions must pass — the evaluation model is AND, not OR.**

The following example defines two conditions with different usages:

```json
"conditions": [
  {
    "conditionType": "effectiveness",
    "conditionUsage": "VISIBILITY",
    "operator": ">=",
    "propertyPath": "system.currentDateTime",
    "value": "2024-01-01T00:00:00.000Z"
  },
  {
    "conditionType": "points",
    "conditionUsage": "REDEEM",
    "operator": ">=",
    "propertyPath": "account.points",
    "value": "5000"
  }
]
```

The coupon becomes visible as soon as the start date passes — no points check runs at visibility time. When the account attempts to redeem, only the `points` condition applies. An account with fewer than 5 000 points will see the coupon in their list but receive `ACCOUNT_NOT_HAVE_ENOUGH_POINTS` when attempting to redeem.

> **There are no built-in OR semantics.**
> If you need an "any of these values" gate — for example, accepting either of two status levels — use the `in` operator with a comma-separated `value` string: `"GOLD,PLATINUM"`. Adding two separate conditions with `==` will require both to pass simultaneously, which is almost certainly not what you want.

> **An empty `conditions` array blocks redemption.**
> A coupon with no conditions at all returns `NO_CONDITIONS_FOUND` when redeemed. The rule engine does not treat zero conditions as "always pass." If a coupon should always be redeemable, add at least one condition that is trivially true — for example an `effectiveness` condition with a start date well in the past and no end date.

---

## Reason Codes

When the rule engine determines that a coupon is not redeemable, it returns one or more reason codes. Each code maps to a specific failed condition or system state. Multiple codes can appear simultaneously when multiple conditions fail in the same evaluation pass.

### Time Window

| Code | What triggered it |
|---|---|
| `NOT_YET_REDEEMABLE` | `system.currentDateTime` is before the configured start value — the effectiveness window has not yet opened. |
| `NO_LONGER_REDEEMABLE` | `system.currentDateTime` is after the configured end value — the effectiveness window has closed. |

### Redemption Count Ceilings

| Code | What triggered it |
|---|---|
| `NO_MORE_REDEEM_BY_PROGRAM` | `coupon.maxRedeem` — the global redemption counter for this coupon has reached its ceiling. |
| `NO_MORE_REDEEM_BY_ACCOUNT` | `account.maxRedeem` — this account has reached the per-account redemption ceiling for this coupon. |
| `NO_MORE_REDEEM_BY_PROMOCODE` | `promocode.maxRedeem` — the promo code presented has reached its own redemption ceiling. |

### Account Attribute Requirements

| Code | What triggered it |
|---|---|
| `ACCOUNT_NOT_HAVE_ENOUGH_POINTS` | `account.points` is below the required threshold. |
| `ACCOUNT_NOT_HAVE_MEMBERSHIP` | `account.anonymous` is true — the account is not linked to a registered user. |
| `ACCOUNT_NOT_HAVE_STATUS_LEVEL` | `account.stateLevel` does not match the required value. |
| `ACCOUNT_NOT_HAVE_RATING_LEVELS` | `account.ratingLevel` does not match any value in the allowed set. |

### Structural and System Errors

| Code | What triggered it |
|---|---|
| `WRONG_INTERACTION_POINT` | `coupon.programUnit` — the redemption is being attempted at an interaction point not listed in the coupon's allowed program units. |
| `NO_CONDITIONS_FOUND` | The coupon's `conditions` array contains no conditions with a `conditionUsage` matching the current evaluation point. |
| `CONDITION_EVALUATION_ERROR` | An error occurred during evaluation — typically a misconfigured condition (mismatched `conditionType`/`propertyPath`) or missing transaction context. |

> **`CONDITION_EVALUATION_ERROR` signals a configuration problem, not a business state.**
> Unlike the other reason codes, this code does not mean the account failed to meet a threshold — it means the rule engine could not evaluate the condition at all. When this code appears, inspect the coupon's condition definitions for type/path mismatches, or check whether the required data context (transaction payload) was present in the call.

## Related Reference and Next Steps

- [Redeem Coupons](/guides/usage/scenarios/redeem-coupons) for the client-side coupon flow that invokes these checks
- [Coupon Service](/guides/usage/capabilities/coupon-service) for how rule evaluation appears in coupon visibility and redemption behavior
- [Coupon API reference](/coupon) for endpoint and schema contract
