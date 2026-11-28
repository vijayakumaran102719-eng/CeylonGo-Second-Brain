# Public information pages

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Content reviewer)

## Purpose and requirements

Provide product information, contact and policy routes. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Open About or Contact → navigate to applicable policy or support information.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | About, Contact, Privacy and Terms routes |
| Backend | Backend handling for contact submission is unverified. |
| API | Public page routes are observed. Contact-service API remains pending confirmation. |
| Data | No database dependency confirmed for static content. |
| Integrations | Content approval and asset permissions; any delivery service remains unverified. |

## Implementation, verification and limitations

Route implementation observed. Verify rendered content, accessibility, and any submission behavior.

## Evidence and related notes

Frontend f96ddd2 and Admin frontend route inventory at aabcdbb. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
