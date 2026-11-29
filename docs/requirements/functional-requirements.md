# CeylonGo - Functional Requirements

**Discover Local. Feel at Home.**

**Status:** Consolidated academic requirements reference; integrated acceptance pending.

## 1. Purpose

This document provides a structured overview of CeylonGo's academic functional requirements.

It is derived from the existing Academic MVP documentation, requirements traceability matrix, module index, and academic scope decisions.

Master Requirements V1.1 remains the academic scope reference. Direct verification against the original canonical document is pending.

This document does not introduce new approved requirements or replace the original numbered clauses.

## 2. User Roles

| Role | Primary Responsibility |
|---|---|
| Traveler | Discover tourism services, plan trips, request bookings, and participate in the travel community |
| Service Provider | Manage an account, publish services, and manage owned services and booking requests |
| Admin | Verify providers and listings, manage platform records, and moderate community content |

The academic demonstration specifies one simple Admin role.

Specialized administrative roles belong to separate platform scope.

## 3. Traveler Functional Requirements

### TR-01 - Traveler Accounts

**Requirement references:** TR-01.1-4

Required capabilities:

- Register a traveler account.
- Sign in and sign out.
- View own profile.
- Edit own profile.

Module: [Traveler Accounts](../modules/traveler/traveler-accounts.md)

### TR-02 - Homestays

**Requirement references:** TR-02.1-6

Required capabilities:

- Browse available homestay listings.
- View homestay details, photos, price, and location.
- Check availability.
- Submit a homestay booking request.
- View owned booking history.

Module: [Homestays](../modules/traveler/homestays.md)

### TR-03 - Bike and Bicycle Rentals

**Requirement references:** TR-03.1-6

Required capabilities:

- Browse bike and bicycle rental listings.
- View rental details and prices.
- Select rental dates.
- Submit rental booking requests.
- View owned rental bookings.

Module: [Rentals](../modules/traveler/rentals.md)

### TR-04 - Adventure Activities

**Requirement references:** TR-04.1-6

Required capabilities:

- Browse adventure activities.
- View activity prices and schedules.
- Select a date and participant count.
- Submit activity booking requests.
- View owned booking history.

Module: [Adventure Activities](../modules/traveler/adventures.md)

### TR-05 - Local Tour Guides

**Requirement references:** TR-05.1-6

Required capabilities:

- Browse local tour guides.
- View guide profiles and prices.
- Check guide availability.
- Submit guide booking requests.
- View owned booking history.

Module: [Local Tour Guides](../modules/traveler/tour-guides.md)

### TR-06 - AI Travel Planner

**Requirement references:** TR-06.1-5

Required capabilities:

- Accept a travel destination.
- Accept trip duration.
- Accept a travel budget.
- Generate a simple travel itinerary.
- Provide travel suggestions.

Module: [AI Travel Planner](../modules/traveler/planner.md)

### TR-07 - Travel Community

**Requirement references:** TR-07.1-5

Required capabilities:

- Create community posts.
- Read community posts.
- Like community posts.
- Comment on community posts.
- Delete posts owned by the author.

Module: [Travel Community](../modules/traveler/community.md)

### TR-08 - Interactive Map

**Requirement references:** TR-08.1-3

Required capabilities:

- Display approved service locations.
- Display map markers.
- Open directions.

Module: [Interactive Map](../modules/traveler/map.md)

### TR-09 - Weather

**Requirement references:** TR-09.1-3

Required capabilities:

- Display destination weather conditions.
- Display temperature.
- Display a basic weather forecast.

Module: [Weather](../modules/traveler/weather.md)

## 4. Service Provider Functional Requirements

### SP-01 - Provider Onboarding and Account

**Requirement references:** SP-01.1-4

Required capabilities:

- Register a provider account.
- Sign in and sign out.
- Manage own profile.
- View the verification decision or pending state.

Module: [Provider Accounts](../modules/provider/provider-accounts.md)

### SP-02 - Provider Service Publishing

**Requirement references:** SP-02.1-7

Required capabilities:

- Select a service category.
- Enter service details.
- Add service photos.
- Set service prices.
- Set service locations.
- Set service availability.
- Submit services for approval.

Module: [Provider Publishing](../modules/provider/publishing.md)

### SP-03 - Provider Service and Booking Management

**Requirement references:** SP-03.1-6

Required capabilities:

- View owned services.
- Edit owned services.
- Update service availability.
- View owned booking requests.
- Accept or reject eligible booking requests.
- View booking history.

Module: [Service Management](../modules/provider/service-management.md)

## 5. Admin Functional Requirements

### AD-01 - Admin Verification

**Requirement references:** AD-01.1-4

Required capabilities:

- View pending provider submissions.
- View pending listing submissions.
- Approve eligible entries.
- Reject eligible entries.

Module: [Admin Verification](../modules/admin/verification.md)

### AD-02 - Admin Platform Management

**Requirement references:** AD-02.1-5

Required capabilities:

- Manage traveler records.
- Manage provider records.
- Manage listing records.
- View bookings.
- Moderate community posts.

Module: [Admin Management](../modules/admin/management.md)

## 6. Shared Booking Requirements

**Requirement references:** BK-01-05

The academic booking workflow must address:

- Booking eligibility.
- Date intervals and service capacity.
- Concurrent booking confirmation.
- Booking history.
- Approved booking transitions and ownership enforcement.

Detailed booking policies and unresolved decisions are maintained in the shared booking and payment rules.

## 7. Shared Payment Requirements

**Requirement references:** PAY-01-04

The academic payment workflow must address:

- Simulated payment success.
- Simulated payment failure.
- Unpaid pay-at-location bookings.
- Separate booking and payment states.
- Absence of real financial charges.

Real payment gateway processing, settlements, and advanced financial workflows belong to separate platform scope.

Module: [Booking and Payments](../modules/shared/booking-and-payments.md)

## 8. Requirements Summary

| Requirement Group | Reference | Module Count |
|---|---|---|
| Traveler | TR-01 to TR-09 | 9 |
| Service Provider | SP-01 to SP-03 | 3 |
| Admin | AD-01 to AD-02 | 2 |
| Shared Booking | BK-01 to BK-05 | Shared |
| Shared Payments | PAY-01 to PAY-04 | Shared |

Total primary academic modules: 14.

The capability lists are grouped summaries of the existing traceability rows. Individual bullets are not assigned new clause identifiers.

## 9. Acceptance and Verification

Functional acceptance requires evidence linked to the applicable requirement identifier.

Evidence should include:

- Requirement reference.
- Test scenario.
- Observed result.
- Frontend and backend revisions.
- Schema profile.
- Evidence reference.
- Relevant approved decisions or deviations.

Integrated academic acceptance remains pending.

## 10. Open Requirements Decisions

The following require confirmation before final academic acceptance:

- Canonical Master Requirements revision.
- Demo Admin configuration.
- Inventory units.
- Cancellation and completion policies.
- Mobile client scope and acceptance.
- Remaining booking and payment policy decisions.

## 11. Related Documentation

- [Academic MVP](academic-mvp.md)
- [Requirements Traceability](traceability.md)
- [Module Status](../modules/index.md)
- [Academic Boundaries](../decisions/academic-boundaries.md)
- [Verification Ledger](../quality/verification-ledger.md)
- [Project Roadmap](../project/roadmap.md)
- [Source Inventory](../project/source-inventory.md)
