# Bike and bicycle rentals

**Requirement** TR-03 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Browse bikes and bicycles, view price and details, select rental dates, submit and view own bookings.

- **TR-03.1** Browse rental vehicles in the approved bike and bicycle scope.
- **TR-03.2** View vehicle details.
- **TR-03.3** View the rental price.
- **TR-03.4** Select rental dates.
- **TR-03.5** Submit a rental booking.
- **TR-03.6** View own rental booking history.

## Workflow

Compare vehicles → select dates → check availability → request → view history.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Bike-rentals routes, detail screens and traveler booking history |
| Backend | rentals.py and bookings.py |
| API examples | `GET /api/v1/rental-vehicles`<br>`GET /api/v1/rental-vehicles/{vehicle_id}/availability`<br>`GET /api/v1/bookings/my` |
| Data | Rental listing/inventory, requested interval, allocations and shared booking/payment records. |
| Integrations | Shared booking lifecycle. Advanced rental gateway and eligibility evidence has separate acceptance gates. |

## Implementation and verification

Source and MVP tests exist. Verify route configuration, pricing and overlapping requests at the selected pair.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
