# Eco-tourism and Experiences

**Scope** Platform extension or separately tracked capability · **Owner** Pending confirmation (Experiences reviewer)

## Purpose and requirements

Support Eco discovery and native reservation workflows beyond academic adventure requirements. This note records observed scope. Confirm extension acceptance requirements with the owner.

## Workflow

Browse experience → select slot → request reservation → provider decides → reconcile permitted payment status.

## Architecture and contract

| Area | Evidence |
| --- | --- |
| Frontend | Experiences feature routes |
| Backend | Legacy Eco routers, reservation and payment services |
| API | Academic /api/v1/activities is a distinct mounted surface. Establish the active native Eco contract on its approved runtime. |
| Data | Experience inventory, reservation and shared booking data; schema and payment ledgers vary by profile. |
| Integrations | Capacity, sandbox payment and external acceptance gates. |

## Implementation, verification and limitations

Partial against the historical audit; offline cash-flow evidence exists. Online activation and external acceptance are pending.

## Evidence and related notes

Frontend f96ddd2 handoff; audited backend 180998f per historical tracker. See the [source inventory](../../project/source-inventory.md), [verification ledger](../../quality/verification-ledger.md) and [known issues](../../quality/known-issues.md).
