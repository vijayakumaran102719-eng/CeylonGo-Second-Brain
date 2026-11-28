# Admin platform management

**Requirement** AD-02 · **Scope** Academic MVP · **Owner** Pending confirmation (admin domain reviewer)

## Purpose and requirements

Manage traveler, provider and listing records, view bookings and moderate community posts.

- **AD-02.1** View and manage travelers.
- **AD-02.2** View and manage service providers.
- **AD-02.3** Manage service listings.
- **AD-02.4** View bookings.
- **AD-02.5** Moderate social feed posts.

## Workflow

Enter Admin workspace → select record → review permitted actions → verify decision and audit outcome.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Admin traveler, provider, listing, booking and community pages |
| Backend | MVP admin.py and community.py |
| API examples | `GET /api/v1/admin/providers`<br>`POST /api/v1/admin/community/posts/{post_id}/moderate`<br>Verify the wider action matrix against the mounted runtime before sign-off. |
| Data | Users, profiles, listings, bookings and community records. |
| Integrations | Admin identity and permissions, provider and community workflows. |

## Implementation and verification

Targeted Admin evidence exists. Full permission and action coverage on the chosen academic pair is pending.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
