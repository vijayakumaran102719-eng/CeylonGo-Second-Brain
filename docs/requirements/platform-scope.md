# CeylonGo - Platform Scope

**Discover Local. Feel at Home.**

**Status:** Consolidated scope reference; canonical requirements and integrated acceptance pending.

## 1. Purpose

This document distinguishes CeylonGo's academic MVP requirements from its broader platform capabilities, commercial vision, and adjacent development scope.

It is derived from the existing Academic MVP documentation, requirements traceability matrix, module index, academic scope decisions, business documentation, and project roadmap.

This document does not replace Master Requirements V1.1 or approve additional academic requirements.

## 2. Scope Classification

| Classification | Description |
|---|---|
| Academic MVP | Capabilities identified within the V1.1 academic scope |
| Shared Requirements | Booking, payment, and quality requirements supporting the academic MVP |
| Platform Extensions | Capabilities tracked separately from the core academic module set |
| Adjacent Scope | Related capabilities requiring independent scope or acceptance confirmation |
| Commercial Vision | Selected business decisions and proposed operational capabilities |
| Open Decisions | Requirements or policies awaiting confirmation |

Scope classification does not establish implementation completion or production readiness.

## 3. Academic MVP Scope

### 3.1 Traveler Modules

| ID | Module |
|---|---|
| TR-01 | Traveler Accounts |
| TR-02 | Homestays |
| TR-03 | Bike and Bicycle Rentals |
| TR-04 | Adventure Activities |
| TR-05 | Local Tour Guides |
| TR-06 | AI Travel Planner |
| TR-07 | Travel Community |
| TR-08 | Interactive Map |
| TR-09 | Weather |

### 3.2 Service Provider Modules

| ID | Module |
|---|---|
| SP-01 | Provider Onboarding and Account |
| SP-02 | Provider Service Publishing |
| SP-03 | Provider Service and Booking Management |

### 3.3 Admin Modules

| ID | Module |
|---|---|
| AD-01 | Admin Verification |
| AD-02 | Admin Platform Management |

The academic MVP contains 14 primary modules.

See [Functional Requirements](functional-requirements.md) and [Requirements Traceability](traceability.md).

## 4. Academic Booking Scope

The academic MVP identifies four bookable tourism service categories:

- Homestays.
- Bike and bicycle rental.
- Adventure activities.
- Local tour guides.

Shared booking requirements cover eligibility, availability, capacity, ownership, booking history, and approved booking transitions.

Remaining booking policy decisions require confirmation.

## 5. Academic Payment Scope

Academic payment choices:

- Simulated payment.
- Unpaid pay-at-location.

Booking and payment states must remain separate.

Academic simulated payments do not generate real financial charges or revenue.

Real gateway processing, settlements, and advanced financial workflows belong to separate platform scope.

See [Booking and Payments](../modules/shared/booking-and-payments.md).

## 6. Academic Administration Scope

The academic requirements specify one simple Admin role for the demonstration.

Academic administration covers provider verification, listing approval, platform record management, booking visibility, and community moderation.

Specialized administrative roles and advanced permission structures belong to separate platform scope.

The exact demo configuration remains pending confirmation.

See [Academic Boundaries](../decisions/academic-boundaries.md).

## 7. Shared Quality Scope

The academic non-functional requirements cover:

- Authorization and ownership.
- Input validation.
- Credential hygiene.
- Privacy.
- Transactional integrity and atomicity.
- Graceful failure.
- Responsive interfaces.
- Representative performance.

Exact numbered clause mapping and unresolved acceptance thresholds require confirmation.

See [Non-Functional Requirements](non-functional-requirements.md).

## 8. Platform Extensions and Adjacent Scope

The following capabilities are tracked separately in the existing module index.

| Capability | Scope Reference |
|---|---|
| Artisan and Small Business | [Artisan Module](../modules/platform-extensions/artisan.md) |
| Eco-tourism and Experiences | [Eco-tourism Module](../modules/platform-extensions/eco.md) |
| Advanced Admin Management | [Advanced Admin](../modules/platform-extensions/advanced-admin.md) |
| Super Admin and Invitations | [Super Admin](../modules/platform-extensions/super-admin.md) |
| Wallet and Commission | [Wallet](../modules/platform-extensions/wallet.md) |
| Personalized Recommendations | [Recommendations](../modules/platform-extensions/recommendations.md) |
| Provider Workspace Extensions | [Provider Workspace](../modules/platform-extensions/provider-workspace.md) |
| Public Information Pages | [Public Pages](../modules/platform-extensions/public-pages.md) |
| Flutter Mobile Scope | [Mobile Scope](../modules/platform-extensions/mobile.md) |

These capabilities must be evaluated using their individual module documentation, source revisions, and verification evidence.

Their inclusion in this table does not imply that they are unimplemented, fully implemented, accepted, or production-ready.

## 9. Mobile Application Scope

Flutter is named as a client in the academic requirements summary.

The authoritative mobile source revision, detailed scope, and acceptance evidence remain pending confirmation.

Responsive web application verification does not establish Flutter application acceptance.

Mobile scope must be confirmed before final academic acceptance.

## 10. Commercial Platform Vision

The broader CeylonGo vision is aligned with five official Unique Selling Points:

- Community-Based Tourism.
- AI-Powered Travel Planning.
- Local Business & Artisan Promotion.
- Integrated Tourism Ecosystem.
- Sustainable & Responsible Tourism.

These strategic commitments extend beyond the minimum academic demonstration.

Their implementation maturity and commercial effectiveness require separate evidence.

## 11. Commercial Business Model

The selected commercial business model includes:

- Hybrid commission and subscription model.
- 10% commission.
- Free provider registration.
- Freemium service listings.
- Optional paid promotions.
- Future online payment and pay-at-location options.
- Domestic and international traveler markets.

Commercial feasibility, pricing details, payment operations, settlement policies, and regulatory requirements remain subject to validation.

See [Business Model](../business/business-model.md).

## 12. Scope Boundary Matrix

| Capability | Academic MVP | Broader Platform |
|---|---|---|
| Four bookable service categories | Included | May be extended |
| Basic AI travel planning | Included | Advanced personalization tracked separately |
| Travel community | Included | Broader community tourism opportunities |
| Interactive map and weather | Included | Further enhancements require review |
| Simple Admin role | Included | Advanced Admin roles tracked separately |
| Simulated payments | Included | Not a live financial operation |
| Pay at location | Included | Commercial policies require validation |
| Real payment gateway | Outside academic payment scope | Commercial scope |
| Wallet and commission | Separate platform scope | Tracked extension |
| Artisan and Small Business | Separate platform scope | Tracked extension |
| Eco-tourism and Experiences | Separate platform scope | Tracked extension |
| Flutter client | Named; scope and acceptance pending | Independently tracked |

This matrix summarizes existing scope boundaries and does not approve new requirements.

## 13. Scope Change Management

Proposed scope changes should record:

- Change description.
- Reason for the change.
- Affected requirement identifiers.
- Academic or commercial classification.
- Impact on modules and dependencies.
- Required acceptance evidence.
- Approval status.
- Related decision reference.

Changes to academic requirements must be confirmed before being treated as approved scope.

See [Decision Index](../decisions/index.md).

## 14. Open Scope Decisions

| Decision | Status |
|---|---|
| Canonical Master Requirements revision | Pending confirmation |
| Academic rubric and acceptance baseline | Pending confirmation |
| Demo Admin configuration | Pending confirmation |
| Inventory units | Pending confirmation |
| Cancellation policies | Pending confirmation |
| Completion policies | Pending confirmation |
| Remaining payment policies | Pending confirmation |
| Flutter source and acceptance | Pending confirmation |
| Commercial financial operations | Pending validation |
| Platform extension acceptance | Module-specific review required |

## 15. Implementation and Acceptance Boundaries

Requirements define expected capabilities.

Source code evidence establishes implementation evidence for specific revisions.

Test results establish observed behavior within a defined environment.

Integrated acceptance requires the approved baseline and supporting verification evidence.

Commercial readiness requires additional operational, financial, security, privacy, and regulatory assessment.

These evidence categories must not be treated as interchangeable.

## 16. Related Documentation

- [Academic MVP](academic-mvp.md)
- [Functional Requirements](functional-requirements.md)
- [Non-Functional Requirements](non-functional-requirements.md)
- [Requirements Traceability](traceability.md)
- [Module Status](../modules/index.md)
- [Academic Boundaries](../decisions/academic-boundaries.md)
- [Project Overview](../project/project-overview.md)
- [Business Model](../business/business-model.md)
- [Official Unique Selling Points](../business/unique-selling-points.md)
- [Project Roadmap](../project/roadmap.md)
- [Release Baselines](../project/release-baselines.md)
- [Verification Ledger](../quality/verification-ledger.md)
- [Source Inventory](../project/source-inventory.md)
