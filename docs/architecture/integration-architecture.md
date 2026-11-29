# CeylonGo - Integration Architecture

**Discover Local. Feel at Home.**

**Status:** Documented integration boundaries; integrated acceptance pending.

## 1. Purpose

This document describes the integration boundaries between CeylonGo application components, database services, external services, and declared mobile clients.

It consolidates existing architecture evidence and academic requirements without establishing new implementation contracts.

## 2. Integration Architecture Overview

```mermaid
flowchart LR
    Web["Angular frontend"]
    API["FastAPI academic runtime"]
    DB["SQL Server"]
    AI["Configured AI service"]
    Map["Configured map service"]
    Weather["Configured weather service"]
    Email["Configured email service"]
    Mobile["Flutter - confirmation pending"]

    Web --> API
    API --> DB
    API --> AI
    API --> Map
    API --> Weather
    API --> Email
    Web -.-> Map
    Mobile -.-> API
```

The diagram represents conceptual integration boundaries.

Dashed connections represent client-side map interactions or mobile integration requiring further confirmation.

## 3. Integration Baseline

| Component | Documented Baseline |
|---|---|
| Frontend | aabcdbb |
| Backend | c6e4394 |
| Backend Runtime | Academic MVP |
| Frontend Framework | Angular |
| Backend Framework | FastAPI |
| Database | SQL Server |
| Schema Capability | MVP upgrades through 1.0.10 |
| Mobile Client | Flutter; confirmation pending |

The documented candidate revisions do not establish an integrated application release.

See [Release Baselines](../project/release-baselines.md).

## 4. Frontend and Backend Integration

Angular domain API clients connect application pages to FastAPI backend contracts.

The integration boundary includes:

- Authentication and account operations.
- Service discovery.
- Booking and payment operations.
- Provider service management.
- Admin verification and management.
- AI travel planning.
- Community operations.
- Interactive map and weather functionality.

The backend provides the authoritative authorization and ownership boundary.

Frontend route guards support navigation and access control but do not replace backend enforcement.

## 5. API Compatibility

The academic runtime is selected through:

- app/main.py
- app/main_mvp.py

Core routers are mounted under both /api and /api/v1.

Individual routers may use different prefix conventions.

Integration verification must confirm:

- HTTP method and exact route.
- Request parameters and payload.
- Authentication requirements.
- Role and ownership requirements.
- Response schema.
- Expected error behavior.
- Frontend client compatibility.

See [API Contract Index](api-contract-index.md).

## 6. Documented API Integration Examples

The following examples are documented for backend candidate c6e4394.

| Integration Area | Example Operation |
|---|---|
| Authentication | POST /api/v1/auth/login |
| Account | GET /api/v1/auth/me |
| Homestays | GET /api/v1/homestays |
| Vehicle Rentals | GET /api/v1/rental-vehicles |
| Adventure Activities | GET /api/v1/activities |
| Tour Guides | GET /api/v1/tour-guides |
| Booking | POST /api/v1/bookings |
| Booking History | GET /api/v1/bookings/my |
| Simulated Payment | POST /api/v1/payments/simulate |
| Provider Profile | GET /api/v1/providers/me |
| Provider Listings | GET /api/v1/provider/listings |
| Admin Verification | GET /api/v1/admin/providers |
| AI Planner | POST /api/v1/itinerary/generate |
| Community | GET /api/v1/community/posts |
| Map | GET /api/v1/map/markers |
| Weather | GET /api/v1/weather/forecast |

These examples are not a complete API specification.

The selected runtime, router mounts, handler schemas, and application revision remain authoritative.

## 7. Database Integration

```mermaid
flowchart TD
    Router["FastAPI router"]
    Service["Application service"]
    Session["SQLAlchemy and MVP session layer"]
    Database["SQL Server"]

    Router --> Service
    Service --> Session
    Session --> Database
```

Database integration supports documented responsibilities for:

- User and provider records.
- Listings and verification.
- Inventory and availability.
- Booking and allocation records.
- Payment records.
- Community and planning records.
- Platform extension data.

Booking eligibility and inventory operations require transactional consistency.

The exact ORM relationships, constraints, and transaction boundaries require source-level verification.

## 8. Database Schema Compatibility

The repository contains an MVP bootstrap, upgrades through 1.0.10, and a separate legacy numbered migration series.

Integration verification must distinguish:

- Available migration scripts.
- Selected application runtime.
- Required schema profile.
- Applied database version.
- Environment-specific migration evidence.

The main database rollout remains unverified.

MVP and legacy database footprints must not be treated as interchangeable without evidence.

See [Schema Profile](../decisions/schema-profile.md).

## 9. AI Travel Planning Integration

**Requirement reference:** TR-06

The academic AI planner supports destination, duration, and budget inputs with simple itinerary suggestions.

Documented API example:

POST /api/v1/itinerary/generate

The integration must be verified for:

- Supported input parameters.
- Request validation.
- Response structure.
- External service availability.
- Predictable failure behavior.
- Appropriate handling of traveler information.

The AI provider, model, SDK, configuration, and exact fallback behavior remain pending confirmation.

## 10. Map Integration

**Requirement reference:** TR-08

The academic interactive map supports approved service locations, map markers, and directions.

Documented API example:

GET /api/v1/map/markers

Some map and directions interactions are launched by the client.

Integration verification should cover:

- Approved service location filtering.
- Location data validation.
- Marker display.
- Directions behavior.
- Unavailable map services.
- Client and backend responsibilities.

The map vendor, SDK version, and exact directions mechanism remain pending confirmation.

## 11. Weather Integration

**Requirement reference:** TR-09

The academic weather capability provides destination weather conditions, temperature, and a basic forecast.

Documented API example:

GET /api/v1/weather/forecast

Integration verification should cover:

- Destination input.
- Weather response structure.
- Temperature and forecast display.
- Invalid or unavailable locations.
- External service failure behavior.

The weather provider, forecast limits, refresh behavior, and exact fallback implementation remain pending confirmation.

## 12. Email Integration

Email is identified as a configured external service in the documented system architecture.

The following require source and environment confirmation:

- Supported email workflows.
- Triggering application events.
- Email service provider.
- Delivery configuration.
- Failure handling.
- Test environment behavior.

This document does not establish that any particular email notification has been implemented or delivered successfully.

## 13. Academic Payment Integration

**Requirement references:** PAY-01 to PAY-04

Academic payment choices are:

- Simulated payment.
- Unpaid pay-at-location.

Documented simulation operation:

POST /api/v1/payments/simulate

Academic simulation does not process real financial charges.

Booking and payment states must remain separate.

Provider decisions must respect the applicable payment guard and booking eligibility.

The effect of simulated payment failure on subsequent booking decisions requires confirmation.

## 14. Commercial Payment and Extension Integration

Real online payment processing, settlements, wallet operations, and commission processing belong to separate platform scope.

The selected business model includes:

- Hybrid commission and subscription model.
- 10% commission.
- Free provider registration.
- Freemium listings.
- Future online payment and pay-at-location options.

These business decisions do not establish implemented financial integrations.

Documented extension API examples include:

- GET /api/v1/provider/wallet
- GET /api/v1/recommendations/home

Each extension requires independent source, environment, and acceptance evidence.

Payment gateway selection, settlement rules, reconciliation, refund policies, and commercial readiness remain pending.

See [Business Model](../business/business-model.md) and [Platform Scope](../requirements/platform-scope.md).

## 15. Mobile Client Integration

Flutter is named as a client in Academic MVP Master Requirements V1.1.

Mobile integration requires confirmation of:

- Authoritative mobile repository.
- Selected source revision.
- API base configuration.
- Authentication compatibility.
- Supported academic workflows.
- Request and response compatibility.
- Error handling.
- Device-level acceptance evidence.

The documented Angular and FastAPI candidate pair does not establish mobile compatibility.

See [Mobile Scope](../modules/platform-extensions/mobile.md).

## 16. Integration Security and Privacy

The following are requirements or proposed verification controls, not confirmed implementation results:

- Enforce backend authentication and authorization.
- Validate resource ownership.
- Validate request parameters and uploaded content.
- Protect credentials and external service configuration.
- Avoid exposing secrets in documentation and logs.
- Limit unnecessary disclosure of personal information.
- Verify transport security for the selected deployment.
- Record sanitized integration evidence.

Actual authentication mechanisms, credential storage, CORS configuration, and transport security require source and environment verification.

See [Non-Functional Requirements](../requirements/non-functional-requirements.md).

## 17. External Service Failure Handling

External dependency failures must not produce misleading application results.

Proposed verification scenarios include:

| Scenario | Expected Quality |
|---|---|
| External service unavailable | Predictable error or approved fallback |
| Request timeout | Controlled failure behavior |
| Invalid external response | Safe validation and handling |
| Missing configuration | Clear configuration failure |
| Invalid user input | Predictable validation response |
| Unauthorized operation | Access denied by the backend |

Exact timeout values, retry policies, rate limits, and fallback strategies require confirmation.

No numeric thresholds are approved by this document.

## 18. Environment Configuration

Each integration verification record should identify:

- Frontend source revision.
- Backend source revision.
- Selected runtime.
- Frontend build configuration.
- API base configuration.
- Database environment and schema profile.
- External service configuration status.
- Test environment.
- Relevant verification evidence.

Actual credentials and secret values must not be included in the Second Brain.

See [Local Environments](../development/local-environments.md).

## 19. Integration Verification Matrix

| Integration | Integrated Acceptance |
|---|---|
| Angular to FastAPI | Pending |
| Authentication and ownership | Pending |
| Backend to SQL Server | Pending |
| Database schema compatibility | Pending |
| Service discovery | Pending |
| Booking and inventory | Pending |
| Academic payment simulation | Pending |
| Pay-at-location | Pending |
| Provider management | Pending |
| Admin management | Pending |
| AI travel planner | Pending |
| Map and directions | Pending |
| Weather | Pending |
| Email | Pending confirmation |
| Flutter client | Pending confirmation |
| Commercial extensions | Separate acceptance required |

Existing historical and isolated verification evidence must remain linked to its original revision and environment.

## 20. Integration Acceptance Evidence

A proposed integration verification record should include:

- Integration or requirement reference.
- Selected application revision pair.
- Runtime and schema profile.
- Test environment.
- Request or workflow scenario.
- Expected behavior.
- Observed behavior.
- Verification result.
- Sanitized evidence reference.
- Known limitations and approved deviations.

See [Verification Ledger](../quality/verification-ledger.md).

## 21. Open Integration Decisions

- Team-approved integrated application baseline.
- Exact external service providers and SDK versions.
- Environment-specific API configuration.
- Main database schema and rollout.
- Authentication and session compatibility.
- Timeout, retry, and fallback policies.
- Flutter source and backend compatibility.
- Commercial payment gateway and settlement architecture.
- Deployment infrastructure and transport security.

These items require additional evidence or approved technical decisions.

## 22. Related Documentation

- [System Architecture](system-overview.md)
- [Technology Stack](technology-stack.md)
- [System Workflows](system-workflows.md)
- [Frontend Architecture](frontend.md)
- [Backend Architecture](backend.md)
- [Data Architecture](data-model.md)
- [API Contract Index](api-contract-index.md)
- [MVP Runtime Decision](../decisions/mvp-runtime.md)
- [Schema Profile](../decisions/schema-profile.md)
- [Release Baselines](../project/release-baselines.md)
- [Source Inventory](../project/source-inventory.md)
- [Requirements Index](../requirements/index.md)
- [Test Strategy](../quality/test-strategy.md)
- [Verification Ledger](../quality/verification-ledger.md)
