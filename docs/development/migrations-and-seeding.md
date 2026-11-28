# Database migrations and seeding

The MVP runtime uses an academic bootstrap and incremental MVP upgrades. Legacy numbered scripts apply to a different migration history. The Full Seeder reference `7c674b8` contains academic seed and isolated schema planning evidence.

1. Identify the selected runtime and schema profile. Check the migration history, upgrade sequence and approved target.
2. Review expected data impact, required backup or checkpoint and rollback procedure with the Database Coordinator.
3. In the authorized isolated target, record the version before and after applying the approved changes. Check constraints and preserve synthetic baseline records.
4. Run the relevant integration tests, rerun safety checks and seed verification. Record environment class and results in the [ledger](../quality/verification-ledger.md).

Main-database rollout and approval are tracked separately. See [data architecture](../architecture/data-model.md) and [release baselines](../project/release-baselines.md).
