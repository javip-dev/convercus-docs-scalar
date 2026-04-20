# External Guide Template

This is a section template, not a rigid checklist. Use the sections that add
value and omit low-value sections.

## Preferred Sections

- `# <Title>`
- `## What This Capability Does`
- `## Key Concepts`
- `## Quick Start` only when it adds unique first-success value that the other
  sections would not already cover
- `## Core Entities Clients Need to Understand` only when the entity model is
  itself the integration challenge
- `## Common Workflows` only for non-obvious workflows, caveats, or
  business-state implications
- `## Client-Relevant Caveats and Constraints`
- `## Related Reference and Next Steps` as an optional, brief closing section

## Writing Rules

- Optimize for fast integration understanding
- Keep terminology aligned with the API reference
- Explain business concepts before edge-case implementation details
- Include the shortest path to first success only when it adds unique guidance
- Keep internal topology out unless it changes client behavior
- Explain reason codes and business-state outcomes when clients must act on them
- If a section would only restate endpoint names or standard HTTP semantics,
  omit it
- Prefer one strong explanatory diagram over multiple decorative or obvious
  diagrams
- Compress schema and entity descriptions unless the entity model is the main
  integration challenge
- When legacy and current routes coexist, explain the coexistence once and move
  on
