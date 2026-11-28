# Provider workspace extensions

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Provider reviewer)

## Purpose and requirements

Support dashboards, category workspaces, reservations, reviews, promotions and finance surfaces beyond the MVP minimum. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Open workspace → select category or operational task → verify role and supported action.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Provider route group and category-specific editors |
| Backend | MVP provider_account.py and listing management; legacy workspace modules separately |
| API | GET /api/v1/provider/dashboard; verify other surfaces against the selected runtime. |
| Data | Provider-scoped listing, schedule, reservation, review and applicable financial records. |
| Integrations | Authorization, shared bookings, media and finance as applicable. |

## Implementation, verification and limitations

Mixed maturity. Mounted MVP dashboard exists; reachability of optional or legacy functions requires evidence.

## Evidence and related notes

Frontend aabcdbb; backend c6e4394; historical provider tracker. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
