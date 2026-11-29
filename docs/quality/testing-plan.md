# CeylonGo - Testing Plan

**Status:** Proposed execution plan; integrated acceptance pending.

## Testing Objectives

- Verify Master Requirements V1.1.
- Verify all 14 academic functional modules.
- Verify shared booking and academic payment requirements.
- Verify role and resource ownership boundaries.
- Verify database consistency.
- Verify responsive interfaces and external service behavior.

## Candidate Baseline

| Component | Reference |
|---|---|
| Frontend | aabcdbb |
| Backend | c6e4394 |
| Runtime | Academic MVP |
| Applied schema | Pending confirmation |
| Test data | Synthetic records |

The candidate pair requires approval before integrated acceptance.

## Testing Layers

1. Unit and contract testing.
2. Frontend and backend integration testing.
3. Isolated SQL Server testing.
4. Browser acceptance testing.
5. External service acceptance.
6. Regression testing.
7. Academic demonstration verification.

## Execution Process

1. Confirm the approved revision pair.
2. Prepare an authorized isolated environment.
3. Confirm schema and integration modes.
4. Execute applicable test scenarios.
5. Record expected and actual results.
6. Investigate failures and exclusions.
7. Rerun affected scenarios after approved fixes.
8. Request acceptance review.

## Completion Criteria

- Applicable requirements have reviewable evidence.
- Blocking failures are resolved or formally reviewed.
- Exclusions and limitations are documented.
- Academic scope deviations are approved.
- Verification records identify the exact environment and revisions.

Numeric performance thresholds and final acceptance authority require confirmation.

## Related Documentation

- [Testing Strategy](test-strategy.md)
- [Test Case Matrix](test-case-matrix.md)
- [Integration Testing](integration-testing.md)
- [Verification Ledger](verification-ledger.md)
- [Requirements Traceability](../requirements/traceability.md)
