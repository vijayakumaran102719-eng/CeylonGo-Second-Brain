# Homestays

**Requirement** TR-02 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Browse and view stays, photos, price and location. Check availability, request a stay and view owned history.

- **TR-02.1** Search and browse homestays.
- **TR-02.2** View homestay details.
- **TR-02.3** View price, photos, and location.
- **TR-02.4** Check availability.
- **TR-02.5** Submit a homestay booking.
- **TR-02.6** View own homestay booking history.

## Workflow

Search → inspect stay → select nights → check availability → request → view decision/history.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Homestay discovery, detail and booking review pages |
| Backend | homestays.py and bookings.py |
| API examples | `GET /api/v1/homestays`<br>`GET /api/v1/homestays/{listing_id}/availability`<br>`POST /api/v1/homestays/{listing_id}/bookings` |
| Data | Listings, media, inventory units, booking allocations and history. |
| Integrations | Shared booking and payment flows. |

## Implementation and verification

Source and MVP tests exist. Unit selection, date boundaries and competing requests need selected-pair acceptance.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
