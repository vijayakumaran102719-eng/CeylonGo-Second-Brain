# Personalized recommendations

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Traveler and privacy reviewers)

## Purpose and requirements

Surface relevant listing suggestions and allow applicable preference and activity controls. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Open eligible discovery surface → view suggestions → review available controls.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Traveler homepage and account surfaces; verify display on the selected revision |
| Backend | MVP recommendations.py and recommendations services |
| API | GET /api/v1/recommendations/home; GET /api/v1/recommendations/me |
| Data | Listing data, traveler activity and applicable settings. |
| Integrations | Eligible listings and privacy review. |

## Implementation, verification and limitations

Backend routes and tests exist. End-to-end display and handling of activity data remain pending.

## Evidence and related notes

Backend c6e4394 and candidate frontend aabcdbb. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
