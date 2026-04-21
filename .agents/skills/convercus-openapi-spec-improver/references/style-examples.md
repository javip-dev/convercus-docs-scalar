# Style Examples

Concrete formatting patterns for use when editing any spec. These are extracted
from the coupon spec and represent the target style for all Convercus OpenAPI
documents.

---

## `servers`

Unless the user explicitly asks for different server entries, use the same
top-level `servers` array as `docs/api-reference/coupon.json`.

```json
[
  {
    "url": "https://staging.convercus.io/",
    "description": "Staging"
  },
  {
    "url": "https://api.convercus.io/",
    "description": "Production"
  }
]
```

Replace empty, partial, or inconsistent `servers` arrays with this canonical
block.

---

## `info.description`

Multi-sentence overview that covers what the service manages end-to-end:

```
"description": "Manage coupon catalog and lifecycle operations, account assignments, batch distribution, promo-code generation, coupon images, and redemption flows across Convercus programs. The service supports both administrative coupon management and account-facing redeemable flows, including asynchronous batch processing for assignments and unique-code generation."
```

Use this structure:

- Sentence one: what the service manages and the primary capabilities.
- Sentence two: operating context such as admin flows, account-facing flows,
  async workflows, or supporting integration workflows.
Keep the focus on what the service does, not on how the document handles legacy
or versioned routes.

---

## `tags`

Every active tag gets a consumer-facing description starting with a verb list.
Legacy tags follow the fixed pattern "Superseded … operations kept visible for
existing integrators."

```json
[
  {
    "name": "Coupons",
    "description": "Create, list, retrieve, update, verify, and change coupon status across the coupon catalog."
  },
  {
    "name": "Coupon Assignments",
    "description": "Assign campaign coupons to accounts, inspect individual assignments, adjust per-account redemption limits, and remove assignments."
  },
  {
    "name": "Coupons Legacy",
    "description": "Superseded coupon operations kept visible for existing integrators."
  }
]
```

---

## `x-tagGroups`

Two fixed groups: `Domains` for active tags, `Legacy` for superseded ones.

```json
[
  {
    "name": "Domains",
    "tags": ["Coupons", "Coupon Assignments", "Assignment Batches", "Redemptions"]
  },
  {
    "name": "Legacy",
    "tags": ["Coupons Legacy", "Assignment Batches Legacy", "Redemptions Legacy"]
  }
]
```

Deprecated operations should be retagged into the matching legacy family rather
than left inside the active domain tag. For example:

```json
{
  "summary": "Register push token",
  "deprecated": true,
  "tags": ["Push Tokens Legacy"]
}
```

---

## `security` and `components.securitySchemes`

Bearer JWT declared in `components.securitySchemes` and applied globally via
top-level `security`. Remove operation-level `security` entries when the same
scheme applies to all routes.

```json
"security": [
  { "Bearer": [] }
],
"components": {
  "securitySchemes": {
    "Bearer": {
      "type": "http",
      "scheme": "bearer",
      "bearerFormat": "JWT"
    }
  }
}
```

---

## `x-enum-descriptions`

Per-value interpretation map placed alongside the enum. Add only where the
value names are not self-explanatory. Do not change enum values.

```json
{
  "type": "string",
  "enum": [
    "INTERNAL_SERVER_ERROR",
    "CONDITION_NOT_FULFILLED",
    "ACCOUNT_LOCKED"
  ],
  "x-enum-descriptions": {
    "INTERNAL_SERVER_ERROR": "Uncontrolled error during coupon redemption.",
    "CONDITION_NOT_FULFILLED": "One or more redemption conditions are not met. The `details` field contains one or more condition codes.",
    "ACCOUNT_LOCKED": "The account trying to redeem the coupon is not ACTIVE."
  }
}
```
