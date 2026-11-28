# Provider service publishing

**Requirement** SP-02 · **Scope** Academic MVP · **Owner** Pending confirmation (provider domain reviewer)

## Purpose and requirements

Choose category, enter details, add photos, set price, location and availability, and submit for approval.

- **SP-02.1** Select an approved service category.
- **SP-02.2** Enter service details.
- **SP-02.3** Upload photos.
- **SP-02.4** Set the price.
- **SP-02.5** Set the location.
- **SP-02.6** Set availability.
- **SP-02.7** Submit the listing for approval.

## Workflow

Create listing → set inventory or schedule → upload synthetic media → submit → await review.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Provider new-listing and category routes |
| Backend | listing_management.py and listings.py |
| API examples | `POST /api/v1/provider/listings`<br>`POST /api/v1/provider/listings/{listing_id}/photos`<br>`POST /api/v1/provider/listings/{listing_id}/submit` |
| Data | Listings, media, inventory, availability and verification records. |
| Integrations | Media handling and Admin listing verification. |

## Implementation and verification

Source and tests exist. Verify public discoverability following approval across the four academic categories.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
