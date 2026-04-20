---
name: convercus-service-docs
description: Create or improve internal and external Convercus service guides from OpenAPI specs and repository evidence. Use this skill whenever the user asks for internal developer documentation, external client-facing guides, service overviews, architecture-backed domain explanations, or documentation derived from specs plus repo behavior. Use it for single services like coupon, federated API surfaces like account, and supporting engines like rule engine.
---

# Convercus Service Docs

Use this skill to create or improve internal and external Markdown guides under
`docs/content/`.

This skill must use the local `convercus-codebase-researcher` skill whenever
repo evidence is needed.

## Scope

This MVP supports:

- guides under `docs/content/` only
- internal and external documentation modes
- create and improve workflows
- spec-backed and repo-backed synthesis

This MVP does not support:

- editing OpenAPI specs
- editing KB registry files
- writing drafts outside canonical docs/content pages
- renaming existing canonical pages unless the user explicitly asks for
  migration work

## Required Inputs

Resolve one or more of:

- service or domain name such as `coupon`, `account`, or `rule engine`
- spec path under `docs/api-reference/`
- target page under `docs/content/`
- target audience intent: `internal` or `external`

## Load Order

1. Read `references/doc-taxonomy.md`
2. Read `references/content-boundary-rules.md`
3. Read the relevant template reference:
- `references/internal-guide-template.md` for internal mode
- `references/external-guide-template.md` for external mode
4. Inspect the matching spec under `docs/api-reference/` when available
5. Inspect any existing page under `docs/content/`
6. Use `.agents/skills/convercus-codebase-researcher/SKILL.md` and its workflow
   to gather only the relevant repos

## Documentation Model

Treat the documentation system as three artifacts:

1. API reference
- derived from OpenAPI
- contract truth

2. Internal guide
- derived from spec plus repo evidence
- system understanding

3. External guide
- derived from spec plus internal guide
- consumer understanding

## Domain Classification

Classify the target as one of:

- `domain service`
- `federated API surface`
- `supporting engine`
- `shared platform capability`

Initial defaults:

- `coupon` -> `domain service`
- `account` -> `federated API surface`
- `rule engine` -> `supporting engine`

Use the classification to shape emphasis, not to force a rigid structure.

## File Rules

Only write under `docs/content/`.

Existing migration-safe mappings for current pilots:

- `coupon` external -> `docs/content/coupon-service.md`
- `account` internal -> `docs/content/account-service.md`
- `rule engine` existing guide -> `docs/content/rule-engine.md`

If the user explicitly targets an existing page, improve that page in place.

If creating a new pair for a domain with no explicit page target:

- external -> `docs/content/<slug>.md`
- internal -> `docs/content/<slug>-internal.md`

Do not rename existing pages unless the user explicitly asks for migration.

## Mode Resolution

Resolve the request as one of:

- internal create
- internal improve
- external create
- external improve

If the user asks for external docs and internal docs do not exist:

1. create internal first
2. then create external

If internal cannot be established confidently from the available spec and repo
evidence, stop and explain that the external guide could not be completed
reliably because the prerequisite internal guide could not be established.

## Internal Guide Rules

Internal guides must be grounded in:

- the spec for contract scope
- repo evidence for ownership, orchestration, async behavior, and gotchas

Clearly distinguish:

- contract-visible behavior
- implementation-backed behavior
- inferred synthesis

Internal guides should:

- lead with the domain or surface purpose
- explain who owns what
- explain service and repository boundaries directly
- call out multi-repo composition
- highlight sync versus async flows
- note important read-after-write caveats or failure modes
- avoid dumping raw implementation trivia without saying why it matters

## External Guide Rules

External guides must be grounded in:

- the spec as contract truth
- the internal guide as the curated systems source

External guides should:

- optimize for integration understanding
- explain the quickest successful path
- keep terminology aligned with the spec
- include business rules, constraints, and reason codes that affect clients
- hide internal topology unless it changes client behavior

Keep externally relevant concepts even when their implementation is internal,
for example:

- coupon rules and redemption constraints
- business-state failure reasons
- eventual consistency caveats that affect integration timing

Keep purely internal implementation details out unless they change client
expectations, for example:

- Redis lock internals
- Kafka choreography details
- gateway composition internals
- repo ownership details

## Working Style

1. Resolve the target domain, mode, and target page
2. Inspect the matching spec and any existing guide
3. Use `convercus-codebase-researcher` to gather only the needed repos
4. Build or improve the internal guide when requested, or when required as a
   prerequisite for external generation
5. Build or improve the external guide from the spec plus the internal guide
6. Keep edits within `docs/content/`
7. Summarize what changed and why

## Output Expectations

For internal guides:

- ownership and boundaries are clear
- participating services or repos are explicit where relevant
- composite or federated behavior is explained when relevant
- async and consistency caveats are surfaced

For external guides:

- quick-start orientation is present
- key concepts and common workflows are clear
- client-relevant rules and business states are documented
- internal architecture is not overexposed

## When To Be Conservative

Stay conservative when:

- repo evidence is incomplete
- the spec and implementation appear to diverge
- the existing guide mixes internal and external concerns awkwardly
- a claim would depend on inferred ownership not proven by the KB or code

When uncertain, narrow the claim and state the uncertainty explicitly.
