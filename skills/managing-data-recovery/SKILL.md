---
name: managing-data-recovery
description: Use when designing database migrations, backups, disaster recovery, retention or restore procedures.
---

# Managing data and recovery

Inventory data stores, versions, volumes, dependencies, sensitivity, retention, recovery point objective (RPO) and recovery time objective (RTO). Select backup strategy accordingly: small DB logical dump where sufficient; physical backup and continuous transaction-log archiving/PITR when needed; provider snapshots with consistency guarantees; object versioning for files. Verify restore tooling matches engine/version. Back up config, encryption keys via separate controlled process, and Terraform state separately.

Automate encrypted off-host backups with least privilege, separate failure domain and retention/immutability where warranted. Validate exit codes, size/checksum, age and destination; alert on missing or failed backup. Never put raw sensitive dumps in public repo or ordinary CI artifacts. Avoid deleting last recoverable copy.

Restore into isolated environment; validate integrity, schema, representative queries and application smoke tests; measure achieved RPO/RTO. Schedule drills and record results. Never restore over production without explicit authorization and recovery plan.

Migrations: test against realistic sanitized data; use expand/contract, lock/timeout controls, single runner, compatibility checks and forward fix/rollback strategy. Separate destructive changes; verify backup and recovery before risky operations.

Deliver backup schedule/scripts, storage and retention config, restore runbook, migration steps, monitoring and drill evidence. Distinguish successful backup from proven recovery.

Reference: https://www.postgresql.org/docs/current/backup.html ; https://www.postgresql.org/docs/current/continuous-archiving.html
