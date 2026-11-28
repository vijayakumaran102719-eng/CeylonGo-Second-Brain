# Adventure activities

**Requirement** TR-04 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Browse activities, inspect prices and schedule, select a date and participant count, submit and view own history.

- **TR-04.1** Browse adventure activities.
- **TR-04.2** View activity details.
- **TR-04.3** View pricing and schedule.
- **TR-04.4** Select a date and number of participants.
- **TR-04.5** Submit an activity booking.
- **TR-04.6** View own activity booking history.

## Workflow

Browse → select a slot and party size → request → provider decides → view history.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Experiences routes and traveler-bookings screens |
| Backend | activities.py and bookings.py |
| API examples | `GET /api/v1/activities`<br>`GET /api/v1/activities/{listing_id}/availability`<br>`POST /api/v1/bookings` |
| Data | Activity listings, availability slots, party size and booking allocations. |
| Integrations | Shared booking rules and simulated payment choices. |

## Implementation and verification

Source and MVP tests exist. Verify capacity under competing requests. Advanced Eco workflows have their own evidence.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
