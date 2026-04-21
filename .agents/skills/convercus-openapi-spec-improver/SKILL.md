---
name: convercus-openapi-spec-improver
description: Improve, standardize, and maintain OpenAPI JSON specs in this repo for Scalar publishing. Use this skill whenever the user asks to clean up a spec, reorganize endpoints by domain, separate active vs legacy routes, improve summaries or descriptions, fix tag metadata, move common auth to top-level security, add enum interpretation help, or align a service spec with the coupon spec conventions.
---

# Convercus OpenAPI Spec Improver

Use this skill to improve an existing OpenAPI JSON file under `docs/api-reference/`
without changing the underlying API contract unless the user explicitly asks for
contract changes.

The default editorial reference is `docs/api-reference/coupon.json`.

## Scope

This MVP supports:

- `docs/api-reference/*.json` only
- in-place edits of the target spec
- Scalar-facing editorial cleanup

This MVP does not support:

- YAML spec editing
- writing drafts instead of canonical files
- changing route shapes, schema fields, enum values, or request/response
  contracts by default

## Load Order

1. Read `references/spec-maintenance.md`
2. Read `references/spec-checklist.md`
3. Inspect the target spec
4. Read `references/style-examples.md` for concrete formatting patterns
5. If the user asks for implementation verification, or if filling a useful
   description requires behavior not proven by the spec alone, use the
   `convercus-codebase-researcher` skill to inspect the relevant service
   implementation before editing

## Required Behavior

### 1. Assess the target spec first

Inspect at least:

- `info`
- top-level `servers`
- top-level `tags`
- `x-tagGroups`
- `paths`
- `components.schemas`
- `components.securitySchemes`
- top-level `security`

Identify:

- missing or weak `info.description`
- missing, partial, or inconsistent `servers`
- missing tag descriptions
- missing or weak `x-tagGroups`
- operation-level auth that should move to top-level `security`
- long or vague summaries
- descriptions that only restate the path
- enum fields that need interpretation help
- versioned families such as `v1`, `v2`, `v3`
- duplicated capabilities across versions
- existing legacy or deprecated patterns
- deprecated operations that are still tagged under active domain tags
- superseded version families that should move to `... Legacy` tags

Normalize top-level `servers` to match `docs/api-reference/coupon.json`
unless the user explicitly asks otherwise. Replace empty, partial, or
inconsistent `servers` arrays with the coupon-style staging and production
entries.

### 2. Reorganize by business domain

Group operations into business-domain tags.

Rules:

- Create a top-level `tags` entry for every active tag
- Give every tag a short consumer-facing description
- Use `x-tagGroups` to group active tags under `Domains`
- If legacy tags exist, create a `Legacy` group
- Keep legacy operations in the same document, but clearly secondary
- Prefer `... Legacy` tag names for superseded groups
- Do not leave deprecated operations inside active domain tags when a legacy tag
  can be derived confidently from the spec structure

### 3. Handle versioned duplicates conservatively

When multiple versioned endpoints serve the same business capability:

- prefer the highest supported version as the active operation family
- keep older equivalent operations visible under legacy tags
- do not delete older operations in this MVP
- do not force equivalence when behavior is materially different or uncertain
- when the spec itself marks an operation as `deprecated: true`, retag that
  operation into the matching `... Legacy` section unless doing so would be
  misleading because no corresponding business-domain legacy family can be
  named safely

Treat two operations as equivalent only when they share:

- the same business action
- the same primary resource
- the same integration purpose
- a clear replacement relationship where the newer route is the preferred one

If uncertain, keep both active and annotate conservatively.

### 3a. Handle deprecated operations explicitly

Deprecated operations must not stay mixed into active domain sections when the
spec already provides enough evidence to separate them.

Rules:

- Treat `deprecated: true` as a strong signal that the operation belongs in a
  legacy section
- Retag deprecated operations from active tags into the matching
  `... Legacy` tag whenever the business-domain mapping is clear from the spec
- Add the missing top-level legacy tag entry if the operation family needs one
- Add or update the `Legacy` `x-tagGroups` entry whenever any deprecated or
  superseded operation is retagged
- Preserve the original path, method, and `deprecated` flag
- Prefer deriving the legacy tag from the active domain tag name, for example
  `Push Tokens` -> `Push Tokens Legacy`
- If a deprecated route has no clear active-domain counterpart, create the
  smallest safe legacy tag that matches the business capability rather than
  leaving it under an active tag

This default should be applied from the spec alone. Repo research is not
required just to separate a clearly deprecated operation into a legacy section.

### 4. Improve summaries and descriptions

Rules:

- make `info.description` describe what the service does before mentioning
  versioning, legacy visibility, or document structure
- keep `summary` short, usually 2 to 5 words
- use action-first wording
- add `description` only when it adds behavior, side effects, constraints,
  async behavior, filtering, paging, or version nuance
- when a good description depends on implementation detail that is missing or
  ambiguous in the spec, use `convercus-codebase-researcher` to verify the
  behavior before writing it
- avoid filler prose for obvious CRUD operations
- focus editorial cleanup on active routes first
- keep legacy summaries neutral and concise

### 5. Standardize enum descriptions

Use the coupon-style pattern:

- field-level `description` for what the enum represents
- `x-enum-descriptions` when per-value interpretation materially helps

Prefer reused enum schemas over repeated inline enums when the spec already has
that structure.

Do not change enum values.

### 6. Standardize authorization

Rules:

- move common auth to top-level `security`
- keep `components.securitySchemes` aligned
- keep operation-level `security` only when an operation intentionally differs

### 7. Preserve contract safety

Do not:

- rename paths
- remove operations
- change request or response shapes
- rename schema fields
- add new required fields
- change enum values
- invent behavior not supported by the spec or verified implementation

If the user explicitly asks for a contract correction, call that out clearly as
a contract change rather than routine editorial cleanup.

## Working Style

1. Confirm the target is a JSON spec under `docs/api-reference/`
2. Read the target spec and the reference guidance
3. If any missing description needs implementation-backed detail, use
   `convercus-codebase-researcher` before editing that part of the spec
4. Derive or improve active and legacy tag structure
5. Move deprecated and clearly superseded operations into `... Legacy` tags
   before polishing summaries so active and legacy cleanup happen in the right
   section
6. Clean up active routes first
7. Clean up legacy routes second
8. Validate the edited file with `jq empty`
9. Summarize what changed, especially:
- tag structure
- security placement
- legacy separation
- enum-description additions
- any descriptions that were informed by verified implementation research

## Output Expectations

When you finish:

- the target JSON validates
- top-level tag descriptions exist
- `x-tagGroups` cleanly separates active and legacy groups when needed
- deprecated operations are not left under active tags when a safe legacy
  grouping can be derived
- summaries are concise
- descriptions add value instead of restating paths
- common auth is visible globally
- enum interpretation help follows the coupon-style pattern where useful

## When To Be Conservative

Stay conservative when:

- versioned routes look similar but not provably equivalent
- auth varies across routes and the reason is unclear
- a description would require implementation assumptions not proven by the spec
- enum value semantics are not obvious from names or nearby docs

When uncertain, prefer sparse and correct edits over broad stylistic rewriting.
Use `convercus-codebase-researcher` before adding any description that would
otherwise depend on guesswork.
