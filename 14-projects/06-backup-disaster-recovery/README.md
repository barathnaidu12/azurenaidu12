# Project 6 — Backup and disaster recovery drill

## Objective
Prove selected workloads can be restored within agreed RTO/RPO. A configured backup policy is not proof of recoverability.

## Build sequence
1. Select a disposable workload and classify its data.
2. Define business-approved RTO/RPO and recovery dependencies.
3. Configure Recovery Services vault or supported backup solution.
4. Run backup and inspect job status/retention.
5. Restore to an isolated target and validate application consistency.
6. Measure elapsed recovery time and data-loss window.
7. Document gaps, owners and remediation; test Site Recovery failover only where applicable.

## Evidence
Record timestamps, redacted backup/restore job identifiers, validation results, measured RTO/RPO and cleanup. Protect evidence that may contain sensitive data.

## Cost
Vault storage, protected instances, transactions, replication, retained snapshots and test environments can incur charges.
