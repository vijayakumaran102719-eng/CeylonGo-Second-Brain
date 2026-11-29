# CeylonGo - Technology Stack

**Discover Local. Feel at Home.**

**Status:** Documented candidate technology stack; integrated release pending.

## 1. Purpose

This document consolidates the technology stack used in the documented CeylonGo architecture.

It is derived from the existing architecture documents, release baselines, source inventory, and technical decision records.

Technology versions and implementation claims are limited to the available documented evidence.

## 2. Technology Stack Overview

| Layer | Technology | Responsibility |
|---|---|---|
| Web Frontend | Angular | User interfaces and application workflows |
| Backend | FastAPI | API endpoints and application services |
| Schema Validation | Pydantic | Request validation and response schemas |
| ORM | SQLAlchemy | Application data access |
| Database | SQL Server | Persistent application data |
| Mobile Client | Flutter | Declared client scope; confirmation pending |
| External Services | Configured integrations | AI, maps, weather, and email |
| Version Control | Git and GitHub | Source and documentation revision management |

## 3. Frontend Technology

### Angular

The documented frontend candidate is `aabcdbb`.

| Property | Documented Value |
|---|---|
| Framework | Angular |
| Manifest Version Range | ^21.2.0 |
| Application Package Version | 0.0.0 |
| Candidate Revision | aabcdbb |
| Candidate Branch | feature/admin-completion-frontend |

### Frontend Responsibilities

- Traveler interfaces.
- Service provider interfaces.
- Admin interfaces.
- Application routing and route guards.
- Lazy feature entry points.
- Domain API clients.
- Loading and error states.
- Responsive user workflows.

The application route composition is located at:

`src/app/app.routes.ts`

Backend authorization remains the authoritative role and ownership boundary.

The exact installed dependency versions and selected build configuration require confirmation.

See [Frontend Architecture](frontend.md).

## 4. Backend Technology

### FastAPI

The documented backend candidate is `c6e4394`.

| Property | Documented Value |
|---|---|
| Framework | FastAPI |
| Application API Metadata Version | 1.1.0 |
| Candidate Revision | c6e4394 |
| Candidate Branch | feature/admin-completion-backend |
| Application Entry Point | app/main.py |
| Academic Runtime | app/main_mvp.py |

The application API metadata version is not the FastAPI framework package version.

### Backend Responsibilities

- API route registration.
- Request and response contracts.
- Application service operations.
- Role and ownership enforcement.
- Booking and inventory operations.
- Academic payment workflows.
- External service integration.
- Database access.

The academic runtime and retained legacy runtime must be treated as separate runtime profiles.

See [Backend Architecture](backend.md).

## 5. Schema Validation

### Pydantic

Pydantic is used for request validation and response schemas.

The documented architecture assigns transport contracts to FastAPI routers and validation and response shaping to Pydantic schemas.

Exact schema fields, validation rules, and installed package versions must be checked against the selected backend revision.

## 6. Object-Relational Mapping

### SQLAlchemy

SQLAlchemy and the MVP session layer connect application services to SQL Server.

The documented data architecture covers:

- Identity and provider profiles.
- Listings and verification.
- Inventory and availability.
- Bookings and allocations.
- Payment records.
- Community and planning records.
- Platform extension data.

Actual entity relationships, foreign keys, transaction boundaries, and constraints require verification against the candidate ORM and DDL.

## 7. Database Technology

### SQL Server

SQL Server is the documented database technology.

The repository contains:

- MVP database bootstrap.
- MVP upgrade sequence through 1.0.10.
- Separate legacy numbered migration series.

The existence of migration scripts establishes source capability, not deployment completion.

The applied database version, SQL Server edition, environment configuration, and main database rollout remain subject to confirmation.

See [Data Architecture](data-model.md) and [Schema Profile](../decisions/schema-profile.md).

## 8. API Communication

The MVP backend mounts core routers under:

- /api
- /api/v1

Individual Admin, wallet, map, recommendations, and weather routers have their own prefix conventions.

The selected runtime, router mounts, handler schemas, and frontend API clients must be checked before establishing integration compatibility.

See [API Contract Index](api-contract-index.md).

## 9. Mobile Technology

### Flutter

Flutter is named as a client in Academic MVP Master Requirements V1.1.

The following remain pending confirmation:

- Authoritative mobile repository.
- Mobile source revision.
- Flutter and dependency versions.
- Implemented mobile capabilities.
- Backend compatibility.
- Academic acceptance evidence.

Responsive Angular web application verification does not establish Flutter application acceptance.

See [Mobile Scope](../modules/platform-extensions/mobile.md).

## 10. External Service Technologies

| Integration Area | Documented Scope |
|---|---|
| Artificial Intelligence | AI travel planning |
| Maps | Service location markers and directions |
| Weather | Destination weather and forecast |
| Email | Configured email service |

Some map and directions interactions are launched by the client.

Specific external service vendors, SDK versions, credentials, configuration, and live availability are not established by this document.

External integration details require separate source and environment verification.

## 11. Version Control and Documentation

Git and GitHub support source and documentation revision management.

The Second Brain uses Markdown documentation and Mermaid diagrams.

Application source revisions must be recorded separately from documentation repository commits.

A documentation commit does not establish an application release.

## 12. Version and Evidence Matrix

| Component | Documented Version or Revision | Evidence Status |
|---|---|---|
| Angular | ^21.2.0 | Manifest range documented |
| Frontend Package | 0.0.0 | Application package metadata |
| Frontend Source | aabcdbb | Candidate snapshot |
| FastAPI Framework | Pending confirmation | Exact package version not established |
| Backend API | 1.1.0 | Application API metadata |
| Backend Source | c6e4394 | Candidate snapshot |
| Pydantic | Pending confirmation | Technology documented |
| SQLAlchemy | Pending confirmation | Technology documented |
| SQL Server | Pending confirmation | Database technology documented |
| MVP Schema | Through 1.0.10 | Repository upgrade capability |
| Flutter | Pending confirmation | Declared client scope |

## 13. Integrated Release Requirements

Before establishing an integrated application release, confirm:

- Team-approved frontend and backend revision pair.
- Selected backend runtime.
- Frontend build configuration.
- Installed dependency versions.
- Applied database schema profile.
- Approved test environment.
- External service configuration.
- Mobile scope and compatibility.
- Linked acceptance evidence.

## 14. Open Technical Decisions

The following require additional evidence:

- Exact dependency versions.
- Runtime and build tool versions.
- SQL Server version and edition.
- Main database schema version.
- External integration providers and configuration.
- Deployment infrastructure.
- Mobile source and compatibility.
- Current remote application branch and merge state.

## 15. Related Documentation

- [System Architecture](system-overview.md)
- [Frontend Architecture](frontend.md)
- [Backend Architecture](backend.md)
- [Data Architecture](data-model.md)
- [API Contract Index](api-contract-index.md)
- [MVP Runtime Decision](../decisions/mvp-runtime.md)
- [Schema Profile](../decisions/schema-profile.md)
- [Release Baselines](../project/release-baselines.md)
- [Source Inventory](../project/source-inventory.md)
- [Requirements Index](../requirements/index.md)
- [Verification Ledger](../quality/verification-ledger.md)
