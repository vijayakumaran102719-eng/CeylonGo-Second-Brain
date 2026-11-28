# Advanced Admin management

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Admin reviewer)

## Purpose and requirements

Operate dashboard, category queues, traveler/provider management, bookings, reports and moderation. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Sign in → open permitted queue → review or decide → check outcome and audit trail.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Admin layout, guards and route group |
| Backend | MVP admin.py plus dedicated Admin routers |
| API | GET /api/v1/admin/providers; the wider contract varies by action. |
| Data | Users, providers, listings, bookings, posts and applicable audit records. |
| Integrations | Role permissions and shared marketplace services. |

## Implementation, verification and limitations

Implemented surfaces and targeted branch evidence exist. Per-page dependencies and integrated release remain pending.

## Evidence and related notes

Frontend aabcdbb and backend c6e4394. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
