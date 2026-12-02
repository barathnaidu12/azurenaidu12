# 13 — Azure interview preparation

## Core areas

1. Subscription/resource-group/management-group hierarchy.
2. Entra ID, RBAC, managed identity and service principals.
3. VNet, subnet, NSG, UDR, peering, VPN, ExpressRoute and Private Link.
4. VM availability, VMSS, disks and patching.
5. Blob redundancy, lifecycle, SAS and private endpoints.
6. Azure SQL/PostgreSQL/Cosmos DB selection and recovery.
7. App Service, Functions, Container Apps and AKS.
8. Terraform state, modules, drift, Bicep and CI/CD.
9. Azure Monitor, KQL, Defender for Cloud and Sentinel.
10. Backup, Site Recovery, cost and Well-Architected design.

## Scenario questions

- A VM is running but SSH is unreachable. What do you check, and in what order?
- A storage account is reachable publicly despite a private endpoint. How do you investigate DNS and network paths?
- A deployment pipeline needs access to Azure without storing a client secret. Design the identity flow.
- An AKS workload cannot access Key Vault. Investigate workload identity, role assignment, DNS and network controls.
- Costs increased after enabling diagnostics. Find the source and reduce cost without losing required audit data.
- A regional outage occurs. Explain failover decisions, data loss expectations and failback controls.

## Answer framework

Use: clarify impact → establish scope → inspect telemetry → isolate fault domain → propose safe change → validate → rollback plan → communicate and document.

For every answer, mention security, blast radius, observability, cost and recovery where relevant. Practice commands in a sandbox rather than memorizing output.
