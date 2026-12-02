# Azure Cloud & DevOps Master Guide

A structured, hands-on Azure learning and portfolio repository covering cloud foundations, architecture, operations, security, automation, Kubernetes, governance and cost management.

> **Lab integrity:** Documentation and example code are not proof of deployment. Each lab includes validation steps; mark it verified only after running it in an Azure subscription and recording evidence. Review estimated costs, quotas, region availability and cleanup before creating resources.

## Learning path

| Stage | Area | Core topics |
|---|---|---|
| 01 | Azure foundations | Global infrastructure, regions, availability zones, subscriptions, resource groups, ARM |
| 02 | Identity and governance | Microsoft Entra ID, RBAC, managed identities, Policy, Management Groups, landing zones |
| 03 | Networking | VNets, subnets, NSGs, routes, peering, VPN Gateway, ExpressRoute, Private Link, DNS, Firewall |
| 04 | Compute | Linux/Windows VMs, VM Scale Sets, availability, images, extensions, Run Command |
| 05 | Storage | Storage accounts, Blob, Files, Queues, Tables, lifecycle, redundancy, SAS and private endpoints |
| 06 | Data services | Azure SQL, PostgreSQL, Cosmos DB, backup, encryption and private access |
| 07 | Application platform | App Service, Functions, Container Apps, API Management, deployment slots |
| 08 | Containers | ACR, AKS, Kubernetes operations, ingress, workload identity, upgrades and autoscaling |
| 09 | DevOps and IaC | Azure DevOps, GitHub Actions, Terraform, Bicep, CI/CD, OIDC and state security |
| 10 | Observability | Azure Monitor, Log Analytics, KQL, Application Insights, alerts, dashboards |
| 11 | Security | Defender for Cloud, Sentinel, Key Vault, network controls, threat detection and incident response |
| 12 | Resilience and FinOps | Azure Backup, Site Recovery, RPO/RTO, Cost Management, budgets and Advisor |
| 13 | Architecture | Well-Architected Framework, reliability, security, performance, operations and cost |
| 14 | Portfolio projects | Seven end-to-end projects with architecture, build, validation and teardown guides |

## Suggested study sequence

1. Learn subscriptions, resource groups, Azure Resource Manager and Entra ID.
2. Build a VNet with segmented subnets, NSGs and private connectivity.
3. Deploy and operate Linux VMs using managed identity and Azure Monitor.
4. Secure Blob Storage and deploy a small application.
5. Learn Terraform and Bicep; use plan/what-if before deployment.
6. Build CI/CD and container workflows, then progress to AKS.
7. Complete the portfolio projects and publish evidence, diagrams and cost notes.

## Repository map

- `01-foundations/` — Azure concepts, hierarchy and core operations
- `02-identity-governance/` — Entra ID, RBAC, Policy and landing zones
- `03-networking/` — network architecture and connectivity
- `04-compute/` — virtual machines and scale sets
- `05-storage/` — storage services and data protection
- `06-databases/` — managed database services
- `07-application-platform/` — PaaS, serverless and API management
- `08-containers-aks/` — ACR, AKS and container operations
- `09-devops-iac/` — pipelines, Terraform and Bicep
- `10-monitoring-logging/` — metrics, logs, KQL and alerting
- `11-security/` — cloud security and SIEM/SOAR
- `12-resilience-finops-architecture/` — backup, DR, cost and architecture
- `13-interview-preparation/` — scenario-based interview preparation
- `14-projects/` — portfolio project guides
- `docs/` — templates, glossary and verification ledger

## Safe lab conventions

- Prefer read-only discovery commands before changes.
- Use a dedicated sandbox subscription and least-privilege identity.
- Never commit credentials, service-principal secrets, private keys, state files or production data.
- Prefer workload identity federation / OIDC over long-lived client secrets.
- Use Terraform plan and Bicep what-if; inspect changes before applying.
- Tag resources with owner, environment, project and expiry.
- Set budgets and alerts, but remember budgets do not automatically stop spending.
- Delete lab resources and verify residual resources, disks, snapshots, public IPs and log retention.

## Validation status

The repository starts as a learning-content baseline. A chapter being documented does not mean its commands were executed. Use [the verification ledger](docs/VERIFICATION.md) to record tool versions, subscription/region (without sensitive identifiers), commands, outcomes, evidence and cleanup.

## Official documentation

- [Azure documentation](https://learn.microsoft.com/azure/)
- [Azure architecture center](https://learn.microsoft.com/azure/architecture/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [Azure CLI reference](https://learn.microsoft.com/cli/azure/)
- [Azure PowerShell](https://learn.microsoft.com/powershell/azure/)
- [Terraform AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Azure Bicep documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)

## Contributions and progress

Follow the chapter template in `docs/SERVICE-CHAPTER-TEMPLATE.md`. Keep examples reproducible, security-conscious and cost-aware. Record unresolved assumptions rather than presenting them as verified facts.
