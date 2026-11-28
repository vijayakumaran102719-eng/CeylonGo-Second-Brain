# Verification ledger

Historical rows below are sanitized reported results. The documentation implementation did not rerun application suites. Refer to [release baselines](../project/release-baselines.md) for the candidate and [source inventory](../project/source-inventory.md) for provenance.

| Evidence | Scope and environment | Reported outcome | Remaining boundary |
| --- | --- | --- | --- |
| Admin final branch submission | Admin feature pair, targeted frontend | 397 passed and production build succeeded | Broader regression and live browser acceptance are separate |
| Admin final branch submission | Selected backend suite | 121 passed, 7 deselected | Record coverage of the excluded checks separately |
| Full offline verification | Narrower backend MVP run | 65 passed | A different selection from the 121-pass run |
| Full offline verification | Broader frontend suite | 1,114 passed, 66 failed | Triage broader failures before claiming release-wide confidence |
| Admin final branch submission and schema records | Isolated SQL Server | MVP upgrade through 1.0.10 and rerun reported | Main database rollout and operational verification pending |
| Browser and external handoffs | DOM checks and local frontend runs | Targeted checks reported | Full live browser, external integrations and email acceptance unverified |

New rows should record date, commit pair, exact suite or scenario, test target class, schema version, data type, results, exclusions, evidence classification and reviewer. See [known issues](known-issues.md).
