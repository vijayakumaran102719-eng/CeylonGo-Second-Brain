# Super Admin and invitations

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Admin reviewer and Database Coordinator)

## Purpose and requirements

Invite and activate authorized Admin accounts and manage the account lifecycle. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Authorized role issues invitation → recipient activates in the approved environment → reviewer checks durable result.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Admin accounts and activation pages |
| Backend | Admin authentication, management and invitation handlers |
| API | Admin contract groups under /api/v1/admin/auth and /api/v1/admin/management. |
| Data | Admin account roles and invitations in the MVP upgrade chain through 1.0.10. |
| Integrations | Email delivery and database profile readiness. |

## Implementation, verification and limitations

Implementation and reported isolated persistence evidence exist. Main database rollout and real email delivery are unverified.

## Evidence and related notes

Frontend aabcdbb and backend c6e4394. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
