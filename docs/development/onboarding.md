# Developer onboarding

1. Ask the team for authorized access to CeylonGo Frontend and Backend and the approved revision pair. Confirm Flutter access separately.
2. Read [release baselines](../project/release-baselines.md), then open the relevant [module note](../modules/index.md).
3. Check the repository’s README and lockfile or requirements file for the toolchain at that revision. The reviewed website is Angular and the backend uses Python, FastAPI, SQLAlchemy and SQL Server.
4. Read the [safe local development guide](local-environments.md), then set up the approved isolated environment using the application repository instructions. Obtain required settings through the team’s controlled workflow.
5. Start the documented MVP entry point and Angular development profile. Check the app points at the intended isolated API and capture an initial smoke result.
6. Use the [test strategy](../quality/test-strategy.md), [database workflow](migrations-and-seeding.md) and [Git workflow](release-workflow.md) before submitting a change.
