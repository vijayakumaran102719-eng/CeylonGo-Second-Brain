# CeylonGo - Deployment Guide

**Status:** Proposed deployment process. Hosting and operational deployment are not confirmed.

## Documented Technology Baseline

- Angular frontend.
- FastAPI backend.
- SQLAlchemy data access.
- SQL Server database.
- Configured external integrations.
- Flutter client source and compatibility pending.

## Environment Planning

| Environment | Purpose |
|---|---|
| Local development | Individual implementation and debugging |
| Isolated testing | Integration and database verification |
| Academic demo | Approved demonstration environment |
| Production | Future authorized operational release |

Actual hosting providers, infrastructure and environment availability require confirmation.

## Deployment Preparation

1. Confirm the approved source revisions.
2. Confirm application runtime and build configuration.
3. Confirm the authorized database target.
4. Review migration and rollback requirements.
5. Configure application settings outside the public vault.
6. Confirm integration modes and credentials handling.
7. Review applicable verification evidence.
8. Obtain required deployment approval.

## Deployment Sequence

- Prepare approved frontend and backend builds.
- Review database backup or checkpoint requirements.
- Apply approved schema changes only to the authorized target.
- Deploy using the approved environment-specific procedure.
- Verify application startup and API connectivity.
- Execute smoke tests and applicable acceptance checks.
- Record deployment outcome and remaining limitations.

## Rollback Planning

Confirm the previous approved application baseline, database recovery procedure, rollback triggers and responsible reviewer before deployment.

## Academic Restrictions

Academic payments use simulation and pay at location.

Do not enable real payment processing, operational settlements or unapproved financial integrations as part of academic deployment.

## Pending Configuration

- Hosting providers.
- Deployment commands.
- Domains and certificates.
- CI/CD configuration.
- Production monitoring.
- Backup and recovery implementation.
- Operational approval.

## Related Documentation

- [Local Environments](local-environments.md)
- [Migrations and Seeding](migrations-and-seeding.md)
- [Release Workflow](release-workflow.md)
- [Release Checklist](release-checklist.md)
- [Release Baselines](../project/release-baselines.md)
