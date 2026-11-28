# Booking and payment rules

**Requirements** BK-01–05 and PAY-01–04 · **Owner** Pending confirmation (booking and payment reviewers)

## Academic workflow

A traveler requests an approved service, picks a payment option, and checks the decision in their history. The owning provider may accept an eligible request or reject it. At confirmation the server must check eligibility and allocate capacity atomically. Persist booking and payment states separately.

```mermaid
flowchart TD
  Request["Eligible service request"] --> Pending["Pending booking"]
  Pending --> Choice{"Payment choice"}
  Choice --> Sim["Record simulated result"]
  Choice --> Location["Record unpaid at location"]
  Sim --> Decision["Provider decision and payment guard"]
  Location --> Decision
  Decision -->|Reject| Rejected["Rejected"]
  Decision -->|Accept and capacity available| Confirmed["Confirmed"]
```

Simulated failure must remain visibly distinct from simulated success. Confirm its exact effect on pending requests against the selected contract. Pay-at-location can permit confirmation while payment stays unpaid. Completion and cancellation actors, cutoffs and inventory units require approval.

## Architecture and evidence

Traveler booking/history and provider decision screens call the MVP backend. Candidate `c6e4394` mounts `POST /api/v1/bookings`, `GET /api/v1/bookings/my`, `PATCH /api/v1/bookings/{booking_id}/status`, `POST /api/v1/payments/simulate` and `POST /api/v1/payments/at-location`. Confirm category-specific adapters against the frontend candidate `aabcdbb`.

Listings, inventory units, slots, bookings, allocations, history and payment records support the flow. Academic integration uses synthetic records and simulated payment. The external gateway is a separate platform dependency.

Source and tests exist. Integrated verification needs all four categories, concurrent availability checks, both payment options and role boundaries. See [traceability](../../requirements/traceability.md) and [demo runbook](../../academic/demo-runbook.md).
