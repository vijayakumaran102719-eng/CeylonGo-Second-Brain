# Weather

**Requirement** TR-09 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Display destination conditions, temperature and a basic forecast.

- **TR-09.1** Display destination weather.
- **TR-09.2** Display temperature and conditions.
- **TR-09.3** Display a basic weather forecast.

## Workflow

Select a destination → request weather → display conditions and forecast or unavailable state.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Weather route and destination widgets |
| Backend | weather.py router and weather service |
| API examples | `GET /api/v1/weather/current`<br>`GET /api/v1/weather/forecast` |
| Data | External response is the source for current weather; no dedicated persistence is required by the brief. |
| Integrations | Weather service availability and timeout handling. |

## Implementation and verification

Mounted routes and tests exist. Live destination results and failure-state behavior need acceptance.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
