# Admin verification

**Requirement** AD-01 · **Scope** Academic MVP · **Owner** Pending confirmation (admin domain reviewer)

## Purpose and requirements

View pending providers and listing submissions, then approve or reject eligible entries.

- **AD-01.1** View pending provider applications.
- **AD-01.2** Approve or reject providers.
- **AD-01.3** Review submitted service listings.
- **AD-01.4** Approve or reject submitted listings.

## Workflow

Open queue → review synthetic evidence → record decision → verify resulting visibility.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Admin verification and category pages |
| Backend | MVP admin.py plus Admin auth router |
| API examples | `GET /api/v1/admin/providers`<br>`POST /api/v1/admin/providers/{provider_id}/decision`<br>`POST /api/v1/admin/listings/{listing_id}/decision` |
| Data | Provider profiles, listing verification, decision records and protected evidence storage. |
| Integrations | Provider onboarding and publishing flows. |

## Implementation and verification

Targeted Admin verification is reported. Validate the selected demo role and complete approval loops.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
