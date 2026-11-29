# CeylonGo - Non-Functional Requirements

**Discover Local. Feel at Home.**

**Status:** Consolidated academic quality requirements; integrated verification pending.

## 1. Purpose

This document provides a structured overview of CeylonGo's non-functional requirements and quality expectations.

It is derived from the existing Academic MVP documentation and requirements traceability matrix.

Master Requirements V1.1 remains the academic scope reference. Direct verification against the original canonical document is pending.

This document does not introduce new approved requirements or numeric acceptance thresholds.

## 2. Requirement Reference

The existing traceability matrix identifies NFR-01-08 as the academic non-functional requirement group.

The following sections organize the documented quality areas. Individual requirement identifiers are not assigned to specific sections until the original numbered clauses are verified.

## 3. Authorization and Ownership

### Quality Objective

Protect platform functionality and user-owned resources through appropriate role and ownership enforcement.

### Quality Expectations

- Enforce traveler, provider, and Admin role boundaries.
- Restrict access to user-owned resources.
- Prevent unauthorized service and booking modifications.
- Enforce authorization at the backend.

### Proposed Verification

- Test authorized and unauthorized requests.
- Test access to resources owned by another account.
- Test role-restricted operations.

## 4. Input Validation

### Quality Objective

Ensure that platform inputs and uploads are validated and appropriately bounded.

### Quality Expectations

- Validate required inputs.
- Enforce applicable input boundaries.
- Validate uploaded files.
- Return predictable errors for invalid requests.

### Proposed Verification

- Test missing and invalid inputs.
- Test boundary conditions.
- Test unsupported and oversized uploads against approved limits.

Exact input and upload limits require confirmation.

## 5. Credential Hygiene

### Quality Objective

Protect authentication credentials and sensitive configuration information.

### Quality Expectations

- Handle authentication credentials securely.
- Protect sensitive configuration values.
- Avoid exposing secrets in public documentation or source control.

### Proposed Verification

- Review authentication configuration.
- Review credential handling.
- Inspect publication artifacts for unintended secret exposure.

## 6. Privacy

### Quality Objective

Protect personal information and restrict inappropriate data exposure.

### Quality Expectations

- Restrict access to private account information.
- Respect resource ownership.
- Avoid unnecessary exposure of personal information.
- Handle research and verification evidence responsibly.

### Proposed Verification

- Review account and booking response data.
- Test unauthorized access to private information.
- Review logs and publication artifacts for sensitive information.

Commercial privacy policies and regulatory compliance require separate review.

## 7. Transactional Integrity and Atomicity

### Quality Objective

Maintain consistent booking and inventory states during concurrent operations.

### Quality Expectations

- Enforce booking eligibility.
- Respect service availability and capacity.
- Prevent conflicting booking confirmations.
- Maintain consistent booking and payment states.
- Apply required inventory operations atomically.

### Proposed Verification

- Test concurrent booking confirmation.
- Test overlapping booking intervals.
- Test capacity exhaustion.
- Test rejected and failed booking operations.
- Verify resulting booking and inventory states.

Inventory units and remaining booking policy decisions require confirmation.

## 8. Graceful Failure and Error Handling

### Quality Objective

Maintain predictable system behavior when operations or external dependencies fail.

### Quality Expectations

- Return predictable application errors.
- Handle external service degradation appropriately.
- Avoid inconsistent application states after failures.
- Communicate unavailable functionality clearly.

### Proposed Verification

- Test AI service failures.
- Test map and weather dependency failures.
- Test invalid requests and unavailable services.
- Verify application behavior after failed operations.

Exact fallback behavior requires module-level confirmation.

## 9. Responsiveness and Usability

### Quality Objective

Provide a usable interface across representative screen sizes.

### Quality Expectations

- Support responsive interface layouts.
- Maintain readable content and usable controls.
- Preserve essential user workflows across supported screen sizes.

### Proposed Verification

- Review representative desktop layouts.
- Review representative mobile layouts.
- Test navigation, forms, and booking workflows.
- Record layout and interaction issues.

Responsive web verification does not establish Flutter mobile application acceptance.

## 10. Performance

### Quality Objective

Establish a representative performance baseline for academic demonstration and verification.

### Quality Expectations

- Evaluate representative application operations.
- Identify significant performance issues.
- Record the environment and workload used for measurements.

### Proposed Verification

- Measure representative API response times.
- Review representative page loading behavior.
- Evaluate booking operations under defined test conditions.
- Record performance results and limitations.

No numeric performance acceptance threshold has been confirmed.

## 11. Quality Verification Matrix

| Quality Area | Proposed Verification Method | Acceptance Status |
|---|---|---|
| Authorization | Role and ownership tests | Integrated verification pending |
| Input Validation | Invalid and boundary input tests | Integrated verification pending |
| Credential Hygiene | Configuration and publication review | Integrated verification pending |
| Privacy | Access and data exposure review | Integrated verification pending |
| Atomicity | Concurrent booking and inventory tests | Integrated verification pending |
| Graceful Failure | Error and dependency failure tests | Integrated verification pending |
| Responsive UI | Representative screen-size testing | Integrated verification pending |
| Performance | Representative workload measurements | Baseline verification pending |

Historical and module-level results are maintained separately in the verification ledger.

## 12. Open Acceptance Criteria

The following details require confirmation where applicable:

- Exact numbered NFR clause mapping.
- Input length and upload size limits.
- Supported browsers and screen sizes.
- Representative performance workloads.
- Numeric performance thresholds.
- External dependency fallback behavior.
- Inventory units and transaction policies.

These open items must not be interpreted as approved numeric or technical requirements.

## 13. Evidence Recording

Quality verification evidence should include:

- Applicable requirement reference.
- Test scenario and expected behavior.
- Observed result.
- Frontend and backend revisions.
- Schema profile.
- Test environment.
- Evidence reference.
- Known limitations and approved deviations.

## 14. Academic and Commercial Boundaries

Academic quality verification does not establish production readiness.

Commercial deployment requires separate assessment of security, privacy, scalability, operational reliability, regulatory compliance, and financial integrations.

## 15. Related Documentation

- [Academic MVP](academic-mvp.md)
- [Functional Requirements](functional-requirements.md)
- [Requirements Traceability](traceability.md)
- [Test Strategy](../quality/test-strategy.md)
- [Verification Ledger](../quality/verification-ledger.md)
- [Known Issues](../quality/known-issues.md)
- [Booking and Payments](../modules/shared/booking-and-payments.md)
- [Academic Boundaries](../decisions/academic-boundaries.md)
- [Source Inventory](../project/source-inventory.md)
