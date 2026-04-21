# Spec Checklist

Use this checklist before and after editing a spec.

## Pre-edit

- Confirm the target file is `docs/api-reference/*.json`
- Inspect `info`, top-level `servers`, `tags`, `x-tagGroups`, `paths`,
  `components.schemas`, `components.securitySchemes`, and top-level `security`
- Detect versioned route families and likely duplicates
- Note deprecated operations and current legacy handling

## Active route cleanup

- Add or improve `info.description`
- Ensure every active top-level tag has a description
- Group active tags under `Domains`
- Shorten summaries to action-first wording
- Add descriptions only where they add behavioral value
- Move common auth to top-level `security` when appropriate

## Legacy handling

- Move superseded route families to `... Legacy` tags when equivalence is clear
- Move deprecated operations out of active tags and into matching
  `... Legacy` tags when the business mapping is clear from the spec
- Keep deprecated flags intact
- Group legacy tags under `Legacy`
- Keep legacy summaries concise and neutral
- Re-open all `deprecated: true` operations after editing and confirm none are
  still filed under active domain tags unless there is a documented reason

## Schema readability

- Add field descriptions where interpretation is non-obvious
- Add `x-enum-descriptions` where enum values need explanation
- Keep arrays of refs as `type: array` with `$ref` in `items`
- Reuse shared schemas instead of duplicating inline structures when already
  supported by the spec

## Validation

- Run `jq empty <target-spec>`
- Confirm top-level `servers` matches `docs/api-reference/coupon.json` unless
  the user explicitly asked for different server entries
- Re-open the tag and security sections after editing
- Confirm no paths, field names, required arrays, or enum values were changed
