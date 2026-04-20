---
name: convercus-service-docs
description: Create or improve internal and external Convercus service guides from OpenAPI specs and repository evidence. Use this skill whenever the user asks for internal developer documentation, external client-facing guides, service overviews, architecture-backed domain explanations, or documentation derived from specs plus repo behavior. Use it for single services like coupon, federated API surfaces like account, and supporting engines like rule engine.
---

# Convercus Service Docs

Use this skill to create or improve Convercus Markdown guides in the canonical
docs tree:

- external guides under `docs/content/`
- internal guides under `docs/content/internal/`

This skill must use the local `convercus-codebase-researcher` skill whenever
repo evidence is needed.

## Scope

This MVP supports:

- guides under `docs/content/` and `docs/content/internal/`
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
- target page under `docs/content/` or `docs/content/internal/`
- target audience intent: `internal` or `external`

## Load Order

1. Read `references/doc-taxonomy.md`
2. Read `references/content-boundary-rules.md`
3. Read the relevant template reference:
- `references/internal-guide-template.md` for internal mode
- `references/external-guide-template.md` for external mode
4. Inspect the matching spec under `docs/api-reference/` when available
5. Inspect any existing page under `docs/content/` or `docs/content/internal/`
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

Only write under:

- `docs/content/` for external docs
- `docs/content/internal/` for internal docs

Existing migration-safe mappings for current pilots:

- `coupon` external -> `docs/content/coupon-service.md`
- `account` internal legacy -> `docs/content/account-service.md`
- `rule engine` existing guide -> `docs/content/rule-engine.md`

If the user explicitly targets an existing page, improve that page in place.

If creating a new pair for a domain with no explicit page target:

- external -> `docs/content/<slug>.md`
- internal -> `docs/content/internal/<slug>.md`

When resolving an internal guide without an explicit target:

1. prefer an existing page under `docs/content/internal/`
2. otherwise, if a legacy internal page exists under `docs/content/`, improve
   it in place unless the user asked to migrate
3. otherwise create `docs/content/internal/<slug>.md`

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
- explain the architecture shape, not just the endpoint list
- call out multi-repo composition
- explain how requests, events, and projections move through the system
- highlight sync versus async flows
- note important read-after-write caveats or failure modes
- include diagrams when they make multi-service behavior easier to understand
- include technical detail when it materially improves understanding of system
  behavior, boundaries, or debugging
- avoid dumping raw implementation trivia without saying why it matters

Internal guides should feel architecture-backed. Prefer showing how the system
actually works over restating OpenAPI operations. When a flow spans services,
versions, queues, or read models, explain that explicitly and connect it back
to why the behavior matters.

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
- avoid restating obvious endpoint behavior that is already clear from route
  names, HTTP verbs, or the API reference
- avoid plain-CRUD workflow sections unless repo evidence shows a
  client-relevant caveat, timing issue, or business-state implication
- mention legacy versus preferred route families once when it matters, then
  stop repeating it
- explain standard HTTP semantics only when implementation diverges from the
  usual expectation or when the distinction changes integration behavior
- prefer a smaller number of higher-signal sections over covering the full
  template mechanically
- surface narrower real behavior when an endpoint name sounds broader than what
  the implementation actually does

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
4. For external guides, filter out behaviors that are obvious from the
   reference alone and keep only contract-plus-implementation insights that
   materially improve integration understanding
5. Build or improve the internal guide when requested, or when required as a
   prerequisite for external generation
6. Build or improve the external guide from the spec plus the internal guide
7. Keep edits within the canonical docs tree for the chosen mode
8. Summarize what changed and why

For internal guides, strongly prefer:

- at least one architecture-oriented section such as architecture overview,
  ownership map, or composition model when repo evidence supports it
- at least one mermaid diagram when there is meaningful multi-step flow,
  multi-service coordination, or versioned/gateway routing worth clarifying
- prose that interprets technical details instead of listing raw implementation
  facts

## Output Expectations

For internal guides:

- ownership and boundaries are clear
- participating services or repos are explicit where relevant
- composite or federated behavior is explained when relevant
- async and consistency caveats are surfaced
- architecture and flow explanations make the service easier to reason about
- diagrams are used when they materially improve understanding

For external guides:

- the guide feels shorter than the API reference, not like a prose copy of it
- key concepts and common workflows are clear
- client-relevant rules and business states are documented
- internal architecture is not overexposed
- non-obvious workflows, caveats, and mental models are prioritized over
  endpoint restatement
- standard REST semantics are not taught unless there is a Convercus-specific
  implication

## When To Be Conservative

Stay conservative when:

- repo evidence is incomplete
- the spec and implementation appear to diverge
- the existing guide mixes internal and external concerns awkwardly
- a claim would depend on inferred ownership not proven by the KB or code

When uncertain, narrow the claim and state the uncertainty explicitly.
