# Documentation Taxonomy

Use this taxonomy when creating or improving Convercus guides.

## Artifact Types

### API reference

- Source: OpenAPI
- Purpose: contract truth
- Audience: developers integrating at endpoint and schema level

### Internal guide

- Source: OpenAPI plus repo evidence
- Purpose: system understanding
- Audience: internal developers, maintainers, reviewers

### External guide

- Source: OpenAPI plus internal guide
- Purpose: consumer understanding
- Audience: client developers, external integrators, product-adjacent users

## Domain Classifications

### Domain service

Use when one service owns a coherent business domain, such as coupon.

### Federated API surface

Use when one API surface is composed across multiple services, such as account.

### Supporting engine

Use when a service mainly exists to support domain behavior elsewhere, such as
rule engine.

### Shared platform capability

Use when a capability spans multiple domains or infrastructure concerns.

## Writing Implications

- Domain services usually center on entities and lifecycle
- Federated API surfaces need stronger ownership and composition explanation
- Supporting engines need stronger explanation of downstream impact
- Shared platform capabilities need careful scoping to avoid becoming vague
