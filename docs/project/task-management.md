# CeylonGo - Task Management

**Status:** Proposed task tracking framework.

## Task Categories

- Requirements.
- Frontend development.
- Backend development.
- Database.
- Integration.
- UI and UX.
- Testing.
- Documentation.
- Academic submission.
- Platform extensions.

## Proposed Task Lifecycle

```mermaid
flowchart LR
    A["Backlog"] --> B["Ready"]
    B --> C["In Progress"]
    C --> D["Review"]
    D --> E["Verification"]
    E --> F["Done"]
    D --> C
    E --> C
```

Blocked tasks should identify their dependency and required resolution.

## Task Record

| Field | Value |
|---|---|
| Task ID | Pending |
| Title | Pending |
| Module | Pending |
| Requirement | Pending |
| Accountable role | Pending |
| Priority | Pending |
| Status | Pending |
| Target date | Pending |
| Dependencies | Pending |
| Evidence | Pending |

## Proposed Priority Levels

- Critical: Blocks academic acceptance or essential release readiness.
- High: Important requirement or integration issue.
- Medium: Non-blocking improvement.
- Low: Optional improvement or future enhancement.

## Completion Criteria

A task is complete only when its applicable acceptance criteria, review and evidence requirements are satisfied.

Task tracking platform and individual assignments require confirmation.

See [Module Acceptance](../modules/module-acceptance.md).
