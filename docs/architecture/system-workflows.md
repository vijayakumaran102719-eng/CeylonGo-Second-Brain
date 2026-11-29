# CeylonGo - System Workflows

**Discover Local. Feel at Home.**

**Status:** Conceptual workflow documentation; integrated verification pending.

## 1. Purpose

This document describes the principal CeylonGo system workflows and the responsibilities of users, application components, and data services.

It consolidates the existing academic requirements, module documentation, architecture references, and scope decisions.

The diagrams represent conceptual workflows rather than verified execution traces or exact implementation sequences.

## 2. Application Workflow Architecture

```mermaid
flowchart TD
    User["Traveler, Provider or Admin"]
    UI["Angular frontend"]
    API["FastAPI routers"]
    Services["Application services"]
    ORM["SQLAlchemy and MVP session layer"]
    DB["SQL Server"]

    User --> UI
    UI --> API
    API --> Services
    Services --> ORM
    ORM --> DB
```

Pydantic schemas support request validation and response shaping.

Backend authorization provides the authoritative role and ownership boundary.

Documented candidate revisions:

- Frontend: aabcdbb.
- Backend: c6e4394.

Integrated execution against an approved revision pair remains pending.

## 3. Traveler Account Workflow

**Requirement reference:** TR-01

Conceptual workflow:

1. Traveler registers an account or signs in.
2. The application processes the account request.
3. The backend enforces authentication and applicable access rules.
4. The traveler accesses authorized functionality.
5. The traveler views or edits their own profile.
6. The traveler signs out.

Exact authentication mechanisms, credential handling, session behavior, and response contracts require source-level verification.

Module: [Traveler Accounts](../modules/traveler/traveler-accounts.md)

## 4. Provider Onboarding Workflow

**Requirement reference:** SP-01

```mermaid
flowchart TD
    Register["Provider registration"]
    Profile["Provider account and profile"]
    Review["Admin verification"]
    Decision{"Verification decision"}
    Approved["Approved provider"]
    Rejected["Rejected provider"]

    Register --> Profile
    Profile --> Review
    Review --> Decision
    Decision -->|Approve| Approved
    Decision -->|Reject| Rejected
```

Providers must be able to view their verification decision or pending state.

The diagram represents the verification responsibility rather than exact database status values.

Eligibility rules and resubmission behavior require module-level confirmation.

Module: [Provider Accounts](../modules/provider/provider-accounts.md)

## 5. Provider Service Publishing Workflow

**Requirement reference:** SP-02

Conceptual workflow:

1. Provider selects a service category.
2. Provider enters service details.
3. Provider adds service photos.
4. Provider specifies price, location, and availability.
5. Provider submits the listing for approval.
6. Admin reviews the listing submission.
7. Admin approves or rejects the eligible entry.

Approved service locations support the academic interactive map.

The exact listing visibility rules, approval transitions, and editing restrictions require verification.

Module: [Provider Publishing](../modules/provider/publishing.md)

## 6. Service Discovery Workflow

**Requirement references:** TR-02 to TR-05

The academic MVP supports four bookable service categories:

- Homestays.
- Bike and bicycle rentals.
- Adventure activities.
- Local tour guides.

Conceptual workflow:

1. Traveler selects a service category.
2. The frontend requests the applicable service listings.
3. The backend processes the discovery request.
4. The traveler views service details and prices.
5. The traveler selects the applicable dates or participant count.
6. Availability and eligibility are evaluated.
7. The traveler submits a booking request.

Category-specific inventory units and booking policies require confirmation.

See [Functional Requirements](../requirements/functional-requirements.md).

## 7. Shared Booking Workflow

**Requirement references:** BK-01-05

```mermaid
flowchart TD
    Discover["Discover service"]
    Availability["Check availability and eligibility"]
    Request["Submit booking request"]
    Pending["Pending booking"]
    Payment["Academic payment choice"]
    Review["Provider reviews request"]
    Decision{"Provider decision"}
    Guard["Check eligibility, payment guard and capacity"]
    Accept["Record acceptance and atomic inventory operation"]
    Reject["Record rejection"]
    Failure["Handle failed guard according to approved policy"]

    Discover --> Availability
    Availability --> Request
    Request --> Pending
    Pending --> Payment
    Payment --> Review
    Review --> Decision
    Decision -->|Accept| Guard
    Decision -->|Reject| Reject
    Guard -->|Eligible| Accept
    Guard -->|Not eligible| Failure
```

Booking confirmation must respect service capacity and ownership.

Eligibility and capacity must be enforced transactionally where required.

The exact failure outcomes, cancellation rules, completion rules, and inventory units remain open decisions.

This diagram does not define new booking state identifiers.

## 8. Academic Payment Workflow

**Requirement references:** PAY-01-04

```mermaid
flowchart TD
    Booking["Booking request"]
    Choice{"Payment choice"}
    Simulation["Simulated payment"]
    Location["Pay at location"]
    Result{"Simulated result"}
    Success["Record simulated success"]
    Failure["Record simulated failure"]
    Unpaid["Record unpaid payment state"]

    Booking --> Choice
    Choice --> Simulation
    Choice --> Location
    Simulation --> Result
    Result -->|Success| Success
    Result -->|Failure| Failure
    Location --> Unpaid
```

Academic payment choices are simulated payment and unpaid pay-at-location.

Booking and payment states must remain separate.

The effect of simulated payment failure on subsequent booking decisions requires confirmation.

No real financial charge is part of the simulated payment workflow.

Real payment gateways, settlements, wallet operations, and commission processing belong to separate platform scope.

See [Booking and Payments](../modules/shared/booking-and-payments.md).

## 9. Provider Service and Booking Management

**Requirement reference:** SP-03

Providers require the ability to:

- View and edit owned services.
- Update service availability.
- View owned booking requests.
- Accept or reject eligible booking requests.
- View booking history.

The backend must enforce role, ownership, eligibility, and capacity requirements.

Module: [Service Management](../modules/provider/service-management.md)

## 10. Admin Verification and Management

**Requirement references:** AD-01 and AD-02

```mermaid
flowchart TD
    Admin["Academic Admin"]
    Verification["Verification operations"]
    Management["Platform management"]
    Providers["Provider submissions"]
    Listings["Listing submissions"]
    Records["Traveler, provider and listing records"]
    Bookings["Booking visibility"]
    Community["Community moderation"]

    Admin --> Verification
    Admin --> Management
    Verification --> Providers
    Verification --> Listings
    Management --> Records
    Management --> Bookings
    Management --> Community
```

The academic demonstration specifies one simple Admin role.

Advanced Admin permissions, Super Admin roles, and invitations belong to separately tracked platform scope.

Modules:

- [Admin Verification](../modules/admin/verification.md)
- [Admin Management](../modules/admin/management.md)

## 11. AI Travel Planner Workflow

**Requirement reference:** TR-06

```mermaid
flowchart TD
    Input["Destination, duration and budget"]
    Request["Itinerary generation request"]
    Service["Configured AI integration"]
    Result["Simple itinerary and suggestions"]

    Input --> Request
    Request --> Service
    Service --> Result
```

External service failures must be handled predictably.

The exact AI provider, model, prompt structure, response schema, and fallback behavior require source and environment verification.

Module: [AI Travel Planner](../modules/traveler/planner.md)

## 12. Travel Community Workflow

**Requirement reference:** TR-07

Travelers require the ability to:

- Create community posts.
- Read community posts.
- Like posts.
- Comment on posts.
- Delete their own posts.

Admin community moderation is covered separately by AD-02.

Ownership and moderation boundaries must be verified.

Module: [Travel Community](../modules/traveler/community.md)

## 13. Interactive Map Workflow

**Requirement reference:** TR-08

Conceptual workflow:

1. The application requests approved service locations.
2. Service locations are displayed as map markers.
3. The traveler selects a relevant location.
4. The application supports opening directions.

Some map and directions interactions are launched by the client.

Exact map integration behavior requires verification.

Module: [Interactive Map](../modules/traveler/map.md)

## 14. Weather Workflow

**Requirement reference:** TR-09

Conceptual workflow:

1. The traveler identifies a destination.
2. The application requests destination weather information.
3. The configured weather integration supplies available information.
4. The application displays conditions, temperature, and a basic forecast.

External service failures and unavailable weather data require predictable handling.

Module: [Weather](../modules/traveler/weather.md)

## 15. Cross-Cutting Workflow Requirements

All applicable workflows must address:

- Authentication and authorization.
- Resource ownership.
- Input validation.
- Privacy.
- Predictable errors.
- External dependency degradation.
- Responsive interfaces.
- Representative performance.
- Transactional integrity where required.

See [Non-Functional Requirements](../requirements/non-functional-requirements.md).

## 16. Workflow Verification Matrix

| Workflow | Requirement Reference | Integrated Acceptance |
|---|---|---|
| Traveler accounts | TR-01 | Pending |
| Homestays | TR-02 | Pending |
| Bike and bicycle rentals | TR-03 | Pending |
| Adventure activities | TR-04 | Pending |
| Local tour guides | TR-05 | Pending |
| AI travel planning | TR-06 | Pending |
| Travel community | TR-07 | Pending |
| Interactive map | TR-08 | Pending |
| Weather | TR-09 | Pending |
| Provider onboarding | SP-01 | Pending |
| Service publishing | SP-02 | Pending |
| Service and booking management | SP-03 | Pending |
| Admin verification | AD-01 | Pending |
| Admin management | AD-02 | Pending |
| Shared booking | BK-01-05 | Pending |
| Academic payments | PAY-01-04 | Pending |

Historical and module-level evidence is maintained in the verification ledger.

## 17. Open Workflow Decisions

- Exact authentication and session behavior.
- Provider and listing approval transitions.
- Category-specific inventory units.
- Booking cancellation and completion policies.
- Simulated payment failure behavior.
- External service fallback behavior.
- Flutter client workflow compatibility.
- Platform extension workflow acceptance.

These items require source evidence or approved decisions before final acceptance.

## 18. Related Documentation

- [System Architecture](system-overview.md)
- [Technology Stack](technology-stack.md)
- [Frontend Architecture](frontend.md)
- [Backend Architecture](backend.md)
- [Data Architecture](data-model.md)
- [API Contract Index](api-contract-index.md)
- [Functional Requirements](../requirements/functional-requirements.md)
- [Requirements Traceability](../requirements/traceability.md)
- [Platform Scope](../requirements/platform-scope.md)
- [Module Status](../modules/index.md)
- [Decision Index](../decisions/index.md)
- [Verification Ledger](../quality/verification-ledger.md)
