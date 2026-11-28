# Travel community

**Requirement** TR-07 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Create, read, like and comment on posts. Allow the author to delete their own post.

- **TR-07.1** Create posts.
- **TR-07.2** View posts.
- **TR-07.3** Like posts.
- **TR-07.4** Comment on posts.
- **TR-07.5** Delete own posts.

## Workflow

Publish → browse → react or comment → remove own post or submit for moderation.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Community feature routes and post screens |
| Backend | community.py and Admin moderation surface |
| API examples | `GET and POST /api/v1/community/posts`<br>`DELETE /api/v1/community/posts/{post_id}` |
| Data | Posts, likes, comments and optional media/reporting data. |
| Integrations | Authentication, moderation and media handling for the applicable flow. |

## Implementation and verification

Source and tests exist. Verify author, unrelated-user and moderator behavior in a single run.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
