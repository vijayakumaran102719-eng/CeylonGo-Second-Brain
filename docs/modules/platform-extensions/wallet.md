# Wallet and commission

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Finance reviewer)

## Purpose and requirements

Expose wallet balances and history and support platform commission demonstration. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Review provider balance → use synthetic transaction → inspect history and authorized Admin summary.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Provider wallet and Admin wallets views |
| Backend | MVP wallet.py and wallet services |
| API | GET /api/v1/provider/wallet; GET /api/v1/admin/wallets/summary |
| Data | Provider wallet and transaction records in the MVP upgrades. |
| Integrations | Booking lifecycle and finance controls. |

## Implementation, verification and limitations

Implemented with targeted offline evidence. Live financial operations and full reconciliation remain unverified.

## Evidence and related notes

Frontend aabcdbb and backend c6e4394. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
