# CeylonGo - User Flows

**Status:** Conceptual user journeys; implemented navigation pending verification.

## Traveler Booking Journey

```mermaid
flowchart TD
    A["Discover services"] --> B["View service details"]
    B --> C["Select applicable dates or participants"]
    C --> D["Submit booking request"]
    D --> E["Academic payment choice"]
    E --> F["Provider decision"]
    F --> G["View booking status"]
```

## Provider Journey

```mermaid
flowchart TD
    A["Register"] --> B["Complete profile"]
    B --> C["Verification review"]
    C --> D["Publish eligible service"]
    D --> E["Listing approval review"]
    E --> F["Manage services and bookings"]
```

## Admin Journey

```mermaid
flowchart TD
    A["Admin sign in"] --> B["Authorized management area"]
    B --> C["Provider verification"]
    B --> D["Listing verification"]
    B --> E["Record management"]
    B --> F["Community moderation"]
```

## AI Planner Journey

Destination, duration and budget inputs lead to itinerary suggestions.

## UX Requirements

- Clear navigation and feedback.
- Predictable validation errors.
- Visible booking and payment states.
- Appropriate access restrictions.
- Recovery from unavailable external services.

Exact transitions and navigation paths require verification.

See [System Workflows](../architecture/system-workflows.md).
