# Provider onboarding and account

**Requirement** SP-01 · **Scope** Academic MVP · **Owner** Pending confirmation (provider domain reviewer)

## Purpose and requirements

Register, sign in and out, manage own profile, and see the verification decision or pending state.

- **SP-01.1** Register a provider account.
- **SP-01.2** Log in and log out.
- **SP-01.3** Manage the provider's own profile.
- **SP-01.4** Await administrator verification and distinguish the pending state from a decision.

## Workflow

Register → submit profile → await decision → view state and access eligible features.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Provider registration, login and welcome surfaces |
| Backend | providers.py and provider_account.py |
| API examples | `POST /api/v1/providers/register`<br>`POST /api/v1/providers/login`<br>`GET and PATCH /api/v1/providers/me` |
| Data | Users, provider profiles and verification state; onboarding materials stay restricted. |
| Integrations | Email delivery where enabled and Admin verification. |

## Implementation and verification

Source and tests exist. Confirm selected frontend entry points and the full verification round trip.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
