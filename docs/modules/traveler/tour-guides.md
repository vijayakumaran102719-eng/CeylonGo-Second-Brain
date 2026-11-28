# Local tour guides

**Requirement** TR-05 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Browse guides, inspect profile and price, check availability, submit a request and view own history.

- **TR-05.1** Browse available local guides.
- **TR-05.2** View a guide's profile.
- **TR-05.3** View guide pricing.
- **TR-05.4** Check guide availability.
- **TR-05.5** Submit a guide booking.
- **TR-05.6** View own guide booking history.

## Workflow

Select guide or package → check availability → request → view decision/history.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Tour guide discovery, profile and booking routes |
| Backend | tour_guides.py and bookings.py |
| API examples | `GET /api/v1/tour-guides`<br>`GET /api/v1/tour-guides/{listing_id}/availability`<br>`GET /api/v1/bookings/my` |
| Data | Guide listings, package and availability data, booking references and history. |
| Integrations | Shared booking and demo payments. |

## Implementation and verification

Mounted source and a guide contract exist. Verify interval conflicts and each history step. Legacy shared-payment proposals are separate.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
