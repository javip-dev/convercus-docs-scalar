# Spec Maintenance Reference

This skill uses the repo guide at `research/spec-maintenance.md` as the
canonical editorial reference.

Read that file before editing any target spec.

Use this local reference as a reminder of the MVP boundaries:

- target files must be under `docs/api-reference/`
- target format is JSON only
- edit the canonical file in place
- preserve contract safety by default
- use `docs/api-reference/coupon.json` as the concrete style reference

If the repo guide and a user request conflict, follow the user request only when
it remains within the MVP boundaries above. Otherwise, explain the limitation.
