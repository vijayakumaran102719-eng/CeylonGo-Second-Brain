# Interactive map

**Requirement** TR-08 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Display approved service locations, show markers and open directions.

- **TR-08.1** Display tourism service locations.
- **TR-08.2** Show location markers.
- **TR-08.3** Open directions using a map service.

## Workflow

Open map → select service marker → launch directions.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Map route and location views |
| Backend | map.py and map catalog services |
| API examples | `GET /api/v1/map/markers` |
| Data | Listing coordinates and publication eligibility; provider directions are external. |
| Integrations | Map display and external directions service. |

## Implementation and verification

Mounted route and tests exist. Verify valid markers, invalid coordinates and directions on the demo target.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
