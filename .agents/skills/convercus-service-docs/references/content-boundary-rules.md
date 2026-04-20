# Content Boundary Rules

Use these rules to decide what belongs in internal versus external guides.

## Internal belongs to

- ownership and service boundaries
- repository participation
- gateway or orchestration composition
- event-driven choreography
- data projections and read models
- operational gotchas
- debugging-relevant caveats

## External belongs to

- key concepts and entities clients must understand
- common workflows and first-success paths
- business rules and constraints that affect integration
- reason codes and state outcomes that affect client behavior
- eventual consistency caveats when they change integration expectations

## Usually internal only

- Redis lock details
- Kafka topic choreography
- repo ownership details
- gateway composition internals
- deployment or operational infrastructure details

## Exception rule

If an internal detail materially changes what a client must do, expect, retry,
or avoid, surface the client-facing implication in the external guide without
dumping the implementation detail itself.

Example:

- Good external phrasing: membership creation may not be immediately visible on
  a read-after-write path because persistence completes asynchronously
- Too internal for external: membership-core persists MEMBERSHIP_CREATED via a
  Kafka consumer after local user snapshot validation
