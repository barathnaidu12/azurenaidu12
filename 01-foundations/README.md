# 01 — Azure foundations

## Azure resource hierarchy

Tenant / Microsoft Entra directory → management groups → subscriptions → resource groups → resources. A resource group is a lifecycle and management boundary, not a hard security boundary. Resources can have independent scopes and dependencies.

## Core concepts

- **Region:** geographic deployment location; verify service and SKU availability.
- **Availability zone:** physically separate datacenter locations within a supported region.
- **Region pair:** selected regions used by some platform recovery designs; not a universal automatic DR mechanism.
- **Azure Resource Manager (ARM):** management plane for deploying and managing resources.
- **Resource provider:** namespace such as `Microsoft.Compute` or `Microsoft.Storage`.
- **Tags:** metadata for ownership, environment, cost allocation and expiry.

## CLI quick start

```bash
az version
az login
az account list --output table
az account show --output table
az account set --subscription "<SUBSCRIPTION_ID>"
az configure --defaults location=eastus
az group list --output table
```

Do not assume the first listed subscription is the intended one. Avoid hardcoding a region without checking availability and data-residency requirements.

## Resource group lab

```bash
az group create --name rg-aznaidu-lab --location eastus --tags environment=lab owner=student
az group show --name rg-aznaidu-lab --output table
az resource list --resource-group rg-aznaidu-lab --output table
```

Cleanup only after confirming the group contains lab resources:
```bash
az group delete --name rg-aznaidu-lab --yes --no-wait
az group exists --name rg-aznaidu-lab
```

## ARM and deployment operations

Understand resource IDs, scopes, deployment history, locks, export limitations, activity logs and idempotent declarative deployments. Use deployment validation before applying templates.

## Exercises

1. Draw the tenant-to-resource hierarchy for a multi-environment organization.
2. Explain the difference between subscription and resource-group scopes.
3. Find service availability for two candidate regions.
4. Create and delete a tagged sandbox resource group; record evidence.

## Official references

- [Azure global infrastructure](https://azure.microsoft.com/explore/global-infrastructure/)
- [Azure Resource Manager overview](https://learn.microsoft.com/azure/azure-resource-manager/management/overview)
- [Manage resource groups](https://learn.microsoft.com/azure/azure-resource-manager/management/manage-resource-groups-portal)
