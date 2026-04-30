# Newsfeed Service

The Newsfeed service manages editorial posts, campaign assignments, target audiences, booking-driven feed messages, and the feed items end users read in the Convercus user app. For the full contract surface, see the [Newsfeed API reference](/newsfeed).

## What This Capability Does

Use the Newsfeed service when you need to:

- create and publish editorial posts
- schedule publication or deletion for later
- assign campaign posts to specific accounts
- define and validate target audiences for campaigns
- create booking-driven feed messages
- read the merged user feed returned by the service

## Key Concepts

### Posts

Posts are localized editorial items. They can be published immediately, scheduled for later, duplicated, or marked as deleted. Some post routes are legacy and remain visible only for older integrations.

### Post kind

`kind` controls how a post reaches end users and which lifecycle operations are available.

| `kind` | Behaviour |
|---|---|
| `PUBLIC` | Visible to all accounts in the program (or filtered by `audience.partnerIds`). Supports scheduled publication via `POST /posts/:postId/schedule` and scheduled deletion via `PATCH /posts/:postId/schedule/delete`. Push notifications are broadcast to the program or partner topic at publish time. |
| `CAMPAIGN` | Visible only to accounts that hold an explicit assignment record. Cannot be scheduled — must be published immediately via `POST /posts/:postId/publish`, which auto-assigns all accounts resolved from `audience` at that moment. Additional accounts can be assigned later via `POST /v2/posts/:postId/accounts/batch`. Push notifications are sent per assignment, not broadcast. Supports per-account content variable interpolation when the `ContentVariables` feature flag is active. |

### Post assignments

Campaign posts can be assigned to individual accounts or batches of accounts. Assignment can also trigger push-notification side effects when enabled.

### Newsfeed items

The feed mixes two item types:

- published posts
- booking-driven newsfeed messages

That is why the read APIs can show both editorial content and account activity in the same response.

### Target audiences

Target audiences define who a campaign post should reach. Audience validation depends on coupon and partner references, so invalid campaign definitions fail before they are used.

## Common Workflows

### Publish a post

Create or update a post, then publish it. If expiry is configured, the service can schedule the post to be removed later. Published campaign content may also be expanded into account assignments.

### Build a campaign audience

Create a target audience, validate it, and resolve the account list before assigning a campaign post. This is the safe path when a campaign needs explicit account-level reach.

### Read the feed

Use the current feed read routes for the merged experience. Older newsfeed routes remain visible for legacy integrations, but the newer feed routes are the preferred ones.

## Client-Relevant Caveats and Constraints

- `group_by_transaction=true` cannot be combined with `type` on the v2 feed read.
- Audience endpoints do not fully support coupon-less or partner-only definitions.
- Scheduled publish and delete actions are handled asynchronously, so the effect is not always immediate.
- The service uses caching, so a fresh write may take a short time to appear in every read path.
- Some post, assignment, and feed routes are legacy-only and remain for older clients.

## Related Reference and Next Steps

- [Newsfeed API reference](/newsfeed) for endpoints and schemas
