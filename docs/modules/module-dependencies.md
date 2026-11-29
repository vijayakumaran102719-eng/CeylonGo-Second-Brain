# CeylonGo - Module Dependencies

**Status:** Conceptual functional dependencies; implementation dependencies require source verification.

## 1. Module Relationships

```mermaid
flowchart TD
    TA["Traveler accounts"]
    PA["Provider accounts"]
    AV["Admin verification"]
    SP["Service publishing"]
    SD["Service discovery"]
    BK["Shared booking"]
    PY["Academic payments"]
    PM["Provider management"]
    AM["Admin management"]

    PA --> AV
    PA --> SP
    SP --> AV
    AV --> SD
    TA --> BK
    SD --> BK
    BK --> PY
    BK --> PM
    PM --> AM
```

The diagram represents functional relationships rather than exact runtime execution order or source-code imports.

## 2. Shared Booking Dependencies

The following academic categories use shared booking requirements:

- Homestays.
- Bike and bicycle rentals.
- Adventure activities.
- Local tour guides.

Booking requirements include eligibility, availability, ownership, transactional capacity enforcement and history.

Academic payment states must remain separate from booking states.

Exact category-specific inventory rules require confirmation.

## 3. Provider Dependencies

Provider workflows involve:

- Provider accounts and profiles.
- Verification decisions.
- Service publishing and listing approval.
- Owned service management.
- Owned booking management.

Exact eligibility and approval transitions require verification.

## 4. Admin Dependencies

The academic Admin module interacts with:

- Provider verification records.
- Listing approval records.
- Traveler and provider records.
- Service listings.
- Booking records.
- Community moderation.

The academic demonstration specifies one simple Admin role.

## 5. External Integration Dependencies

| Module | Integration Boundary |
|---|---|
| AI travel planner | Configured AI service |
| Interactive map | Approved service locations and map integration |
| Weather | Configured weather service |

Exact external vendors, configuration and live connectivity remain pending.

## 6. Cross-Cutting Dependencies

Applicable modules require:

- Authentication and authorization.
- Resource ownership.
- Input validation.
- Privacy.
- Predictable error handling.
- Responsive interfaces.
- Transactional consistency where required.

## 7. Platform Extensions

Platform extensions require separate dependency and acceptance verification.

Commercial payments, settlements and wallet operations must not be treated as verified academic payment dependencies.

Flutter compatibility remains pending confirmation.

## 8. Related Documentation

- [Module Catalogue](module-catalogue.md)
- [System Workflows](../architecture/system-workflows.md)
- [Integration Architecture](../architecture/integration-architecture.md)
- [Booking and Payments](shared/booking-and-payments.md)
- [Platform Scope](../requirements/platform-scope.md)
