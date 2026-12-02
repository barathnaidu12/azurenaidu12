# 02 — Identity and governance

## Microsoft Entra ID

Understand tenants, users, groups, service principals, app registrations, managed identities, authentication methods, Conditional Access and identity protection. Prefer managed identities for Azure-hosted workloads and federated credentials for CI/CD.

## Azure RBAC

RBAC combines security principal + role definition + scope. Use the narrowest scope that supports the task. Distinguish control-plane permissions from data-plane permissions; a role that can manage a storage account does not automatically grant blob data access.

Read-only discovery:
```bash
az role definition list --name "Reader" --output table
az role assignment list --all --include-inherited --output table
az ad signed-in-user show
```

Example role assignment (requires authorization; review scope first):
```bash
az role assignment create --assignee-object-id "<PRINCIPAL_OBJECT_ID>" --assignee-principal-type ServicePrincipal --role Reader --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>"
```

## Governance controls

- Management groups and subscription organization
- Azure Policy definitions, initiatives, assignments and exemptions
- Resource locks and deployment stacks
- Naming, tagging, allowed locations and diagnostic settings
- Landing zones, platform subscriptions and application landing zones

## Safe policy workflow

Start with audit effect, inspect non-compliance, remediate known issues, then consider deny or modify effects. Understand exemptions and policy evaluation delays. Never apply a deny policy to production without change approval and rollback.

## Exercises

1. Create a role/scope matrix for a developer, operator and auditor.
2. Design management-group hierarchy for dev/test/prod.
3. Draft a policy initiative for required tags and allowed regions.
4. Explain managed identity versus service principal secret.

## Official references

- [Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/overview)
- [Managed identities](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
- [Azure Policy](https://learn.microsoft.com/azure/governance/policy/overview)
- [Cloud Adoption Framework landing zones](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
