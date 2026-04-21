# Coupon Spec Maintenance Guide

Use this guide when updating [`docs/api-reference/coupon.json`](/Users/javierprado/workspace/github.com/javip-dev/convercus-docs-scalar/docs/api-reference/coupon.json).

## What We Standardize

The Coupons spec follows three documentation layers:

1. Service summary
2. Domain tag descriptions
3. Per-endpoint summaries and descriptions

Keep the language operational and concrete. The goal is to help someone scanning the API reference understand what each area does without reading every schema.

## 1. Service Summary

Add the broad service description in `info.description`.

Principles:

- Explain the service scope, not one endpoint.
- Mention the major capability areas only once.
- Keep it to one or two sentences.
- Cover both management flows and account-facing flows when relevant.

Current pattern:

```json
"info": {
  "description": "Manage coupon catalog and lifecycle operations, account assignments, batch distribution, promo-code generation, coupon images, and redemption flows across Convercus programs. The service supports both administrative coupon management and account-facing redeemable flows, including asynchronous batch processing for assignments and unique-code generation.",
  "title": "Coupon API",
  "version": "2.0.0"
}
```

## 2. Domain Tags

Define reusable tag descriptions in the top-level `tags` array, not inside `x-tagGroups`.

Principles:

- Each domain tag should answer: what can I do in this section?
- Write one sentence per tag.
- Use verb-led phrasing: `Create, list, retrieve...`
- Keep related operations grouped under one clear business domain.

Example pattern:

```json
"tags": [
  {
    "name": "Coupons",
    "description": "Create, list, retrieve, update, verify, and change coupon status across the coupon catalog."
  },
  {
    "name": "Coupon Assignments",
    "description": "Assign campaign coupons to accounts, inspect individual assignments, adjust per-account redemption limits, and remove assignments."
  },
  {
    "name": "Assignment Batches",
    "description": "Create and monitor asynchronous coupon assignment batches, including score-driven batches and batch error pagination."
  }
]
```

Important:

- `x-tagGroups` is only for grouping tags in the UI.
- The descriptions belong to the matching objects in the top-level `tags` array.

## 3. Endpoint Summary And Description

For each operation:

- `summary` should be short and scannable.
- `description` should add the missing detail the summary does not cover.

Recommended format:

- `summary`: 2 to 5 words, action-first.
- `description`: 1 sentence, sometimes 2 if needed.

Examples:

- `summary`: `Create account assignment batch`
- `description`: `Create an asynchronous account-assignment batch for a campaign coupon. Supports validity and visibility windows, optional notifications, selection criteria, and per-account redemption limits.`

- `summary`: `List assignment batches`
- `description`: `List assignment batches for the coupon with paging and sorting.`

## 4. Legacy / NodeLegacy Endpoints

For deprecated endpoints, keep them understandable but clearly secondary.

Principles:

- Keep `deprecated: true`.
- Place them under a `... Legacy` tag.
- Keep summaries short and neutral.
- Describe what the endpoint still does, without selling it as the preferred integration path.
- Do not remove useful behavior detail just because the endpoint is legacy.

Recommended style:

- Tag name: `Coupons Legacy`, `Assignment Batches Legacy`, `Images Legacy`, `Redemptions Legacy`
- Tag description: `Superseded ... operations kept visible for existing integrators.`
- Endpoint summary: still action-oriented, for example `List batch assignments`
- Endpoint description: factual, for example `Returns a list of batch assignation operations`

If an old endpoint already has a correct technical description, prefer keeping it rather than rewriting aggressively.

## 5. Editing Rules

When updating the file:

- Never duplicate object keys such as two `description` fields in the same operation object.
- Keep one `summary` and one `description` per operation.
- Do not change `operationId` unless there is a deliberate compatibility reason.
- Do not move endpoints between modern and legacy tags unless the grouping is intentionally being refactored.
- Preserve existing schemas and response structures unless the task is specifically about correctness, not documentation quality.

## 6. Quick Checklist

Before finishing a Coupons spec update, verify:

- `info.description` gives a complete service-level summary.
- Every main domain tag has a top-level `tags[].description`.
- Legacy tags also have descriptions.
- Updated endpoints have a concise `summary`.
- Updated endpoints have a useful `description`.
- Deprecated endpoints remain clearly marked and grouped under legacy tags.
- The JSON parses cleanly.

Validation command:

```sh
jq empty docs/api-reference/coupon.json
```
