# Program Service

The Program service manages loyalty-program setup and maintenance across Convercus. It covers program configuration, partner and store hierarchy, interaction points, catalog structures, tags, status levels, rating settings, resources, blacklists, and operational records. For the full contract surface, see the [Program API reference](/programs).

## What This Capability Does

Use the Program service when you need to:

- configure a program and its app-specific settings
- create and maintain partners, stores, interaction points, and related catalog structures
- manage tags, custom properties, endpoints, rating settings, and status levels
- upload or retrieve program resources such as logo assets
- inspect program operations and understand asynchronous deletion behavior

## Key Concepts

### Program configuration

Program configuration is split across the general config endpoint and app-specific subresources. A change can take a short time to show up everywhere because reads are briefly cached.

### Partner and store hierarchy

Partners and stores are the operational structure under a program. They are also the parent context for interaction points and several catalog flows.

### Reference data

Tags, custom properties, endpoints, groups, subgroups, items, rating config, rating levels, status level sets, and blacklists are all program-scoped reference data. They are managed through separate routes, but they belong to the same program setup flow.

## Common Workflows

### Set up a new program surface

Most integrations start by creating or updating the program config, then adding partners, stores, catalog data, and the operational settings that the rest of the platform depends on.

### Upload program assets

Partner creation and update flows can include a base64 logo payload. In that case, the service uploads the asset before saving the partner record.

### Update operational settings

Use the rating and status-level routes when you need to tune how the program behaves at runtime. These settings are part of the same program surface, but they have their own validation rules.

### Delete program data

Deletion is asynchronous. If you remove a program-scoped object, expect a short delay before every read path has converged.

## Client-Relevant Caveats and Constraints

- Program config reads are cached briefly, so a fresh update may not be visible immediately.
- Deletion is asynchronous, so cleanup can lag behind the initial response.
- Resource and logo uploads are delegated to a shared resource service, so invalid or oversized payloads fail before partner persistence.
- Versioned routes coexist for some resource families. Prefer the newest route for the specific action you need, but do not assume every newer route replaces every older one.

## Related Reference and Next Steps

- [Program API reference](/programs)
- [Partner](/guides/key-concepts/partners) for the business structure under a program
- [Store](/guides/key-concepts/stores) for outlet-level context inside the hierarchy
- [Interaction Point](/guides/key-concepts/interaction-points) for request-origin and channel context
