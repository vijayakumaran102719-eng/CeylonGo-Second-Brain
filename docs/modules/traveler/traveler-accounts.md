# Traveler accounts

**Requirement** TR-01 · **Scope** Academic MVP · **Owner** Pending confirmation (traveler domain reviewer)

## Purpose and requirements

Register, sign in, sign out, and view or edit your own profile.

- **TR-01.1** Register a traveler account.
- **TR-01.2** Log in.
- **TR-01.3** Log out.
- **TR-01.4** View and edit the traveler's own profile.

## Workflow

Register → verify email where enabled → sign in → edit profile → sign out.

## Architecture and contract

| Area | Observed surface |
| --- | --- |
| Frontend | Login, register, check-email and traveler-account routes |
| Backend | auth.py and account.py |
| API examples | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login`<br>`GET and PATCH /api/v1/auth/me`<br>`POST /api/v1/auth/logout` |
| Data | Users and account settings; account recovery and email challenge data where enabled. |
| Integrations | Email delivery and optional federated sign-in. |

## Implementation and verification

Auth/account source and backend tests exist. Live email, session behavior and ownership across the selected client pair are pending.

## Evidence and related notes

Frontend candidate `aabcdbb`, route groups under `src/app`. Backend candidate `c6e4394`, route wiring in `app/main_mvp.py` and handlers under `app/routers`. Requirements authority is Academic MVP V1.1. See [source inventory](../../project/source-inventory.md), [traceability](../../requirements/traceability.md), [API contracts](../../architecture/api-contract-index.md) and [verification ledger](../../quality/verification-ledger.md).
