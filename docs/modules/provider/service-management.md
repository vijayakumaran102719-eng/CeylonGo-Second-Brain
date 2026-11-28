# Provider service and booking management

**Requirement** SP-03 · **Scope** Academic MVP · **Owner** Pending confirmation (provider domain reviewer)

## Purpose and requirements

View and edit owned services, update availability, and view, accept or reject owned booking requests and see history.

- **SP-03.1** View own service listings.
- **SP-03.2** Edit own service details.
- **SP-03.3** Update own service availability.
- **SP-03.4** View booking requests for own services.
- **SP-03.5** Accept or reject booking requests for own services.
- **SP-03.6** View booking history for own services.

## Workflow

Select owned listing → update schedule → review request → accept/reject → verify history.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Provider dashboard, listing edit, availability and booking pages |
| Backend | listing_management.py, provider_account.py and bookings.py |
| API examples | `GET /api/v1/provider/listings`<br>`PATCH /api/v1/provider/listings/{listing_id}`<br>`PATCH /api/v1/bookings/{booking_id}/status` |
| Data | Listings, schedules, booking decisions and history. |
| Integrations | Traveler booking flow and approved payment conditions. |

## Implementation and verification

Source and tests exist. Verify cross-provider isolation, capacity and history for each category.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
