# 12 — Resilience, FinOps and architecture

## Resilience

Design for failure domains: zone, region, service and dependency. Define RTO/RPO per workload. Distinguish high availability from disaster recovery and backup. Azure Backup protects supported workloads; Site Recovery orchestrates replication/failover for supported scenarios. Neither removes the need for restore/failover tests.

## Recovery exercise

1. Inventory critical resources and dependencies.
2. Define business-approved RTO/RPO.
3. Configure backup and retention for a sandbox workload.
4. Restore to an isolated target and validate data/application consistency.
5. Record actual recovery time and gaps.
6. Test failback only where supported and planned.

## FinOps

Use Cost Management exports, budgets, Advisor recommendations, tags, reservations/savings plans, autoscaling, rightsizing and storage lifecycle. Budgets alert; they are not a hard spending cap. Include network egress, log ingestion/retention, backup and idle resources.

## CLI discovery

```bash
az advisor recommendation list --output table
az consumption budget list --output table
az resource list --tag environment=lab --output table
```

Command availability and permissions can vary by subscription agreement and CLI extension.

## Well-Architected review

Assess reliability, security, cost optimization, operational excellence and performance efficiency. Capture trade-offs and evidence, not just scores.

## Exercises

1. Write an RTO/RPO plan for a two-tier application.
2. Run a restore drill and report measured RTO.
3. Compare reserved capacity with pay-as-you-go for a steady workload.
4. Build a monthly cost review and remediation backlog.

## Official references

- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [Azure Backup](https://learn.microsoft.com/azure/backup/backup-overview)
- [Azure Site Recovery](https://learn.microsoft.com/azure/site-recovery/site-recovery-overview)
- [Cost Management](https://learn.microsoft.com/azure/cost-management-billing/cost-management-billing-overview)
