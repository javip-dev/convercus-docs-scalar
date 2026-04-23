# Update Semantics FAQ

## What is the main update risk in Convercus integration flows?

Assuming that every update behaves like a field-level patch. Some flows are effectively full replacements for part of the state, so omitted values can disappear.

## When is `PUT` risky?

Use replace-style updates only when the client intentionally owns the full object state. If the UI edits only a subset of fields, sending a replace can clear fields the operator never intended to change.

## Are custom properties patch-safe?

For user profile PATCH, normal profile fields are patched field by field. `customProperties` is different: omit it to keep the current array. If you include `customProperties`, Convercus stores the submitted array as the full next value, so entries left out of the request are removed.

If you need to change one custom property through profile PATCH, read the user first, merge the change into the current array, and send the full desired `customProperties` array. When possible, use the single-property endpoints under `/users/{userId}/customproperties/{custompropertyId}` instead.

## Are membership opt-ins patch-safe?

Treat membership opt-in writes as full-set updates unless the contract you are using clearly documents additive behavior. If the client sends only the changed opt-in, unspecified values may be dropped.

## How should clients protect themselves?

- read current state before writing when the UI edits partial state
- choose replace versus partial update intentionally
- avoid manufacturing incomplete arrays for custom properties or opt-ins
- confirm resulting state after important consent or profile changes

## Related Capability Guides

- [User Service](/guides/usage/capabilities/user-service)
- [Account Service](/guides/usage/capabilities/account-service)

## Related API References

- [User API reference](/user)
- [Account API reference](/account)
