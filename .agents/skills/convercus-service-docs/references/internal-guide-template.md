# Internal Guide Template

This is a section template, not a rigid checklist. Use the sections that add
value and omit low-value sections.

## Preferred Sections

- `# <Title>`
- `## Service or Surface Summary`
- `## Architecture Overview`
- `## What This Domain Owns`
- `## Ownership and Boundaries`
- `## Core Entities or Read Models`
- `## Main Flows`
- `## Participating Services and Repositories`
- `## Data Sources and Composition`
- `## Sync vs Async Behavior`
- `## Failure Modes and Gotchas`
- `## Related Specs and Adjacent Domains`

## Writing Rules

- Lead with purpose, not implementation trivia
- Name the real owner or owners directly
- Explain the architecture shape, not just the API shape
- Explain multi-repo composition clearly
- Explain how requests, events, and projections move through the system
- Distinguish contract-visible behavior from implementation evidence
- Call out eventual consistency and read-after-write caveats where relevant
- Use diagrams whenever they materially clarify the guide
- Prefer at least one mermaid diagram for multi-service or multi-step flows
- Include technical detail when it improves understanding, debugging, or
  ownership clarity
