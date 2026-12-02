# Project 1 — Highly available three-tier application

## Outcome

Deploy a web, application and data tier with controlled ingress, private workloads, zone-aware design where supported, centralized telemetry and repeatable IaC.

## Reference architecture

Internet → Application Gateway/WAF or Front Door → web/application tier (App Service or VM Scale Set) → private Azure SQL. Use VNet integration/private endpoints, Key Vault, managed identities, Azure Monitor and zone redundancy where supported by the selected SKUs and region.

## Build sequence

1. Select region/SKUs after checking zone and service availability.
2. Create resource group, VNet, subnets, NSGs and route design.
3. Deploy data service with private access, backups and Entra authentication.
4. Deploy application tier with managed identity and Key Vault references.
5. Add ingress, TLS, health probes and WAF policy.
6. Configure diagnostics, availability tests, alerts and dashboards.
7. Automate with Terraform or Bicep and pipeline approvals.

## Validation

Test normal requests, unhealthy backend behavior, database connectivity, identity permissions, private DNS, zone distribution and alert delivery. Record latency and availability baseline.

## Security and cost

No public database endpoint; least-privilege identities; secrets in Key Vault; TLS; WAF; budgets and tags. Watch App Gateway, database compute, NAT, logs and egress costs.

## Cleanup

Remove only project-owned resources after evidence export. Check retained backups, logs, disks, public IPs, DNS zones and private endpoints.
