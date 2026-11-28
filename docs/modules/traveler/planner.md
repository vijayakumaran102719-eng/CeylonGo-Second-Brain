# AI travel planner

**Requirement** TR-06 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Accept destination, duration and budget, then produce a simple itinerary and suggestions.

- **TR-06.1** Enter a destination.
- **TR-06.2** Enter travel duration.
- **TR-06.3** Enter a budget.
- **TR-06.4** Generate a simple day-by-day itinerary.
- **TR-06.5** Display suggested destinations and activities.

## Workflow

Enter trip constraints → generate → review day-by-day result or service-unavailable state.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | AI planner routes and itinerary display |
| Backend | itinerary.py, planner.py and planner services |
| API examples | `POST /api/v1/itinerary/generate`<br>`POST /api/v1/ai/planner/conversations` |
| Data | Saved conversation, turns and trip records for persistence flows. |
| Integrations | Server-side AI integration; weather/map enrichment where applicable. |

## Implementation and verification

Implementation and tests exist. Verify actual service response, timeouts and invalid input in the approved environment.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
