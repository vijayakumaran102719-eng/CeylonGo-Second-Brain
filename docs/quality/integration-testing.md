# CeylonGo - Integration Testing

**Status:** Integrated acceptance pending.

## Integration Boundaries

- Angular frontend and FastAPI backend.
- FastAPI services and SQL Server.
- Traveler, provider and Admin workflows.
- Shared booking and payment states.
- AI, map, weather and email integrations.
- Flutter client compatibility, subject to source confirmation.

## Preconditions

- Approved frontend and backend revision pair.
- Confirmed academic runtime.
- Authorized isolated database.
- Confirmed schema profile and applied version.
- Synthetic accounts and service records.
- Approved external integration modes.

## Verification Areas

### Frontend and Backend

Verify route compatibility, API contracts, authentication, ownership, validation and error handling.

### Database

Verify approved migrations, rerun behavior, constraints, booking allocation consistency and concurrent confirmation.

### Academic Payments

Verify simulation and pay-at-location behavior without real financial charges.

### External Services

Verify configured modes, expected responses, unavailable states and appropriate data exposure.

### Browser Acceptance

Execute representative traveler, provider and Admin journeys with responsive and accessible interaction checks.

## Historical Evidence

Existing reported results are maintained in the verification ledger.

The broader frontend suite reported 1114 passed and 66 failed. These failures require reproduction and triage at the selected revision.

Historical targeted results do not establish integrated release acceptance.

## Related Documentation

- [Verification Ledger](verification-ledger.md)
- [Known Issues](known-issues.md)
- [API Contract Index](../architecture/api-contract-index.md)
- [Integration Architecture](../architecture/integration-architecture.md)
- [Release Baselines](../project/release-baselines.md)
