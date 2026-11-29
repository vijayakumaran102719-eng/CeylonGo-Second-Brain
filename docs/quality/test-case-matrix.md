# CeylonGo - Test Case Matrix

**Status:** Proposed acceptance scenarios derived from documented requirements. Integrated execution pending.

## Academic Functional Tests

| Test ID | Requirement | Scenario | Expected Behavior |
|---|---|---|---|
| TC-001 | TR-01 | Register, sign in and manage own profile | Authorized account operations succeed |
| TC-002 | TR-02 | Browse and request a homestay | Eligible request and owned history are available |
| TC-003 | TR-03 | Browse and request bike or bicycle rental | Applicable dates and availability are validated |
| TC-004 | TR-04 | Request an adventure activity | Date and participant capacity are validated |
| TC-005 | TR-05 | Request a local tour guide | Eligible request and owned history are available |
| TC-006 | TR-06 | Submit destination, duration and budget | Itinerary and suggestions are returned |
| TC-007 | TR-07 | Create, like, comment and delete own post | Authorized community actions succeed |
| TC-008 | TR-08 | Browse approved service locations | Markers and directions are available |
| TC-009 | TR-09 | Request destination weather | Conditions and basic forecast are displayed |
| TC-010 | SP-01 | Register provider and inspect verification status | Own account and status are accessible |
| TC-011 | SP-02 | Submit service listing | Required details are validated and submitted |
| TC-012 | SP-03 | Manage owned services and booking requests | Authorized operations succeed |
| TC-013 | AD-01 | Review provider and listing submissions | Eligible approval or rejection is recorded |
| TC-014 | AD-02 | Manage records and moderate community | Authorized Admin operations succeed |

## Shared Booking and Payment Tests

| Test ID | Scenario | Expected Behavior |
|---|---|---|
| TC-015 | Ineligible booking request | Request is rejected appropriately |
| TC-016 | Unavailable inventory | Capacity constraints are enforced |
| TC-017 | Concurrent confirmation | Inventory is not overallocated |
| TC-018 | Unrelated account accesses booking | Ownership restrictions are enforced |
| TC-019 | Invalid booking transition | Unapproved transition is prevented |
| TC-020 | Simulated payment success | Appropriate simulated payment result is recorded |
| TC-021 | Simulated payment failure | Failure is recorded without a real charge |
| TC-022 | Pay at location | Payment remains unpaid until an approved applicable transition |
| TC-023 | Booking and payment states | States remain independently represented |

Exact cancellation, completion and simulated failure policies require confirmation.

## Cross-Cutting Tests

| Test ID | Scenario | Expected Behavior |
|---|---|---|
| TC-024 | Unauthorized role access | Protected operations are denied |
| TC-025 | Invalid input or upload | Predictable validation response |
| TC-026 | Credential and privacy review | Restricted information is not exposed |
| TC-027 | External service unavailable | Graceful failure response |
| TC-028 | Responsive browser checks | Representative layouts remain usable |
| TC-029 | Performance baseline | Measurements recorded against approved targets |
| TC-030 | Migration rerun | Approved rerun behavior and consistency verified |

## Execution Record

For each scenario record:

- Exact requirement clause.
- Preconditions and synthetic test data.
- Frontend and backend revisions.
- Runtime and applied schema version.
- Expected and observed result.
- Pass, fail, blocked or not run.
- Evidence reference and reviewer.

All scenarios in this matrix are pending integrated execution.

See [Requirements Traceability](../requirements/traceability.md) and [Verification Ledger](verification-ledger.md).
