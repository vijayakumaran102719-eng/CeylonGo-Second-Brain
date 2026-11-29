# CeylonGo - Technical Architecture

**Discover Local. Feel at Home.**

**Status:** Consolidated technical architecture documentation; integrated release and acceptance pending.

## 1. Overview

This section provides a central reference for CeylonGo's system architecture, technology stack, frontend, backend, database, API contracts, system workflows, and integration boundaries.

The documentation is based on existing candidate source evidence, academic requirements, release baselines, and technical decision records.

It does not establish production readiness or an integrated application release.

## 2. Architecture Documentation

| Document | Purpose |
|---|---|
| [System Architecture](system-overview.md) | High-level system components and relationships |
| [Technology Stack](technology-stack.md) | Technologies, documented versions, and evidence boundaries |
| [Frontend Architecture](frontend.md) | Angular application structure and frontend responsibilities |
| [Backend Architecture](backend.md) | FastAPI runtime, services, schemas, and API registration |
| [Data Architecture](data-model.md) | Database domains, conceptual relationships, and schema profiles |
| [API Contract Index](api-contract-index.md) | Documented API contract examples |
| [System Workflows](system-workflows.md) | Academic user and application workflows |
| [Integration Architecture](integration-architecture.md) | Application, database, external service, and mobile integration boundaries |

## 3. High-Level System Architecture

```mermaid
flowchart TD
    Traveler["Traveler"]
    Provider["Service Provider"]
    Admin["Admin"]
    Web["Angular frontend"]
    API["FastAPI academic runtime"]
    ORM["SQLAlchemy and MVP session layer"]
    DB["SQL Server"]
    External["Configured external services"]
    Mobile["Flutter - confirmation pending"]

    Traveler --> Web
    Provider --> Web
    Admin --> Web
    Web --> API
    API --> ORM
    ORM --> DB
    API --> External
    Web -.-> External
    Mobile -.-> API
```

External services include configured AI, map, weather, and email integrations.

The dashed frontend connection represents client-side map or directions interactions.

The dashed mobile connection represents declared client scope requiring confirmation.

This diagram is conceptual and does not establish exact deployment topology.

## 4. Technology Stack Summary

| Layer | Technology |
|---|---|
| Web Frontend | Angular |
| Backend | FastAPI |
| Schema Validation | Pydantic |
| ORM | SQLAlchemy |
| Database | SQL Server |
| Mobile | Flutter - confirmation pending |
| API Communication | HTTP API contracts |
| Version Control | Git and GitHub |
| Documentation | Markdown and Mermaid |

See [Technology Stack](technology-stack.md) for documented versions and limitations.

## 5. Candidate Application Baseline

| Component | Documented Evidence |
|---|---|
| Academic Requirements | Master Requirements V1.1 |
| Frontend Candidate | aabcdbb |
| Frontend Branch | feature/admin-completion-frontend |
| Angular Manifest Range | ^21.2.0 |
| Frontend Package Metadata | 0.0.0 |
| Backend Candidate | c6e4394 |
| Backend Branch | feature/admin-completion-backend |
| Backend API Metadata | 1.1.0 |
| Backend Runtime | Academic MVP |
| Database Schema Capability | MVP upgrades through 1.0.10 |
| Mobile Source | Pending confirmation |

The frontend and backend revisions are documented candidates rather than a team-approved integrated release.

See [Release Baselines](../project/release-baselines.md) and [Source Inventory](../project/source-inventory.md).

## 6. Frontend Architecture

The Angular application is organized around traveler, provider, and Admin route groups.

Frontend responsibilities include:

- Application routing.
- User interfaces.
- Feature components.
- Route guards.
- Domain API clients.
- Loading and error states.
- Responsive application workflows.

The documented application route composition is located at:

src/app/app.routes.ts

Backend authorization remains authoritative.

See [Frontend Architecture](frontend.md).

## 7. Backend Architecture

The documented backend candidate uses FastAPI routers, application services, Pydantic schemas, SQLAlchemy, and SQL Server.

The academic runtime is selected through:

- app/main.py
- app/main_mvp.py

Core routers are mounted under /api and /api/v1.

Individual routers have their own prefix conventions.

The retained legacy runtime must be distinguished from the academic MVP runtime.

See [Backend Architecture](backend.md) and [MVP Runtime Decision](../decisions/mvp-runtime.md).

## 8. Data Architecture

The documented data responsibilities include:

- User accounts and provider profiles.
- Service listings and verification.
- Inventory and availability.
- Bookings, allocations, and history.
- Payment records.
- Community and planning records.
- Platform extension data.

The repository contains MVP bootstrap and upgrade scripts through 1.0.10 and a separate legacy numbered migration series.

The main database rollout and applied schema version remain unverified.

See [Data Architecture](data-model.md) and [Schema Profile](../decisions/schema-profile.md).

## 9. Academic System Workflows

| Workflow Group | Requirement Reference |
|---|---|
| Traveler Accounts | TR-01 |
| Service Discovery and Booking | TR-02 to TR-05 |
| AI Travel Planning | TR-06 |
| Travel Community | TR-07 |
| Interactive Map | TR-08 |
| Weather | TR-09 |
| Provider Accounts | SP-01 |
| Service Publishing | SP-02 |
| Provider Service Management | SP-03 |
| Admin Verification | AD-01 |
| Admin Management | AD-02 |
| Shared Booking | BK-01 to BK-05 |
| Academic Payments | PAY-01 to PAY-04 |

The academic MVP contains nine traveler modules, three provider modules, and two Admin modules.

Shared booking and payment requirements apply across the relevant academic workflows.

See [System Workflows](system-workflows.md) and [Requirements Index](../requirements/index.md).

## 10. Integration Boundaries

| Integration | Documented Scope |
|---|---|
| Angular and FastAPI | Application API communication |
| FastAPI and SQL Server | Application data access |
| AI Service | Travel planning |
| Map Service | Approved service locations and directions |
| Weather Service | Destination weather and forecast |
| Email Service | Configured external service |
| Academic Payments | Simulation and unpaid pay-at-location |
| Flutter Client | Declared scope; compatibility pending |
| Commercial Extensions | Separate verification and acceptance |

Exact external service providers, dependency versions, configuration, and live connectivity require confirmation.

See [Integration Architecture](integration-architecture.md).

## 11. Academic and Commercial Boundaries

The academic architecture supports the four documented bookable categories:

- Homestays.
- Bike and bicycle rentals.
- Adventure activities.
- Local tour guides.

Academic payment choices are simulated payment and unpaid pay-at-location.

The academic demonstration specifies one simple Admin role.

Real payment processing, settlements, wallet operations, advanced Admin permissions, and other platform extensions require separate evidence and acceptance.

Flutter remains a declared client scope item requiring confirmation.

See [Platform Scope](../requirements/platform-scope.md) and [Academic Boundaries](../decisions/academic-boundaries.md).

## 12. Architecture Quality Requirements

Applicable technical quality requirements include:

- Authentication and authorization.
- Resource ownership enforcement.
- Input and upload validation.
- Credential hygiene.
- Privacy.
- Transactional consistency.
- Predictable errors.
- External service degradation.
- Responsive interfaces.
- Representative performance.

These requirements do not establish verified implementation results.

Numeric quality thresholds and exact NFR clause mapping remain pending.

See [Non-Functional Requirements](../requirements/non-functional-requirements.md).

## 13. Architecture Evidence Status

| Area | Status |
|---|---|
| High-Level Architecture | Documented |
| Technology Stack | Consolidated |
| Frontend Architecture | Candidate evidence documented |
| Backend Architecture | Candidate evidence documented |
| Data Architecture | Conceptual and source evidence documented |
| API Contracts | Candidate examples documented |
| System Workflows | Conceptual workflows documented |
| Integration Architecture | Integration boundaries documented |
| Exact Dependency Versions | Pending confirmation |
| Main Database Rollout | Unverified |
| External Service Connectivity | Pending verification |
| Flutter Source and Compatibility | Pending confirmation |
| Integrated Application Release | Pending |
| Production Readiness | Not established |

## 14. Technical Decisions and Open Questions

The following require additional source evidence or approved decisions:

- Team-approved frontend and backend revision pair.
- Exact dependency and runtime versions.
- Selected frontend build configuration.
- Applied database schema profile.
- Database deployment environment.
- Category-specific inventory rules.
- Booking cancellation and completion policies.
- Simulated payment failure behavior.
- External integration providers and configuration.
- Authentication and session compatibility.
- Mobile source and academic acceptance.
- Deployment infrastructure and transport security.
- Commercial extension readiness.

See [Decision Index](../decisions/index.md) and [Project Roadmap](../project/roadmap.md).

## 15. Architecture Verification

Before establishing an integrated technical baseline, confirm:

1. Approved application source revisions.
2. Selected backend runtime.
3. Frontend build and API configuration.
4. Installed dependency versions.
5. Applied database schema profile.
6. External integration configuration.
7. Requirement and module compatibility.
8. Security and ownership boundaries.
9. Representative workflow verification.
10. Linked acceptance evidence.

Verification results must identify the applicable revision, runtime, schema profile, environment, and evidence reference.

Historical verification must not be treated as current integrated acceptance without supporting evidence.

## 16. Proposed Architecture Change Management

Architecture changes should record:

- Change description and technical justification.
- Affected components and requirements.
- API and database compatibility implications.
- Security and privacy implications.
- Academic or commercial scope classification.
- Migration or deployment considerations.
- Required verification evidence.
- Approval status and related decision reference.

This process is a proposed documentation practice and does not establish a new team-approved policy.

## 17. Related Documentation

- [Project Overview](../project/project-overview.md)
- [Vision and Mission](../project/vision-and-mission.md)
- [Requirements Index](../requirements/index.md)
- [Requirements Traceability](../requirements/traceability.md)
- [Module Status](../modules/index.md)
- [Business Model](../business/business-model.md)
- [Decision Index](../decisions/index.md)
- [Source Inventory](../project/source-inventory.md)
- [Release Baselines](../project/release-baselines.md)
- [Local Environments](../development/local-environments.md)
- [Migrations and Seeding](../development/migrations-and-seeding.md)
- [Test Strategy](../quality/test-strategy.md)
- [Verification Ledger](../quality/verification-ledger.md)
- [Known Issues](../quality/known-issues.md)
- [Submission Checklist](../academic/submission-checklist.md)

[Back to the Second Brain dashboard](../../README.md)
