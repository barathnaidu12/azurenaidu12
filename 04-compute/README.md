# 04 — Azure compute

## Virtual machines

Learn VM sizes, images, disks, availability zones/sets, VM Scale Sets, extensions, boot diagnostics, host maintenance, reservations and spot capacity. Choose a size based on CPU, memory, disk and network requirements—not CPU count alone.

## Safe discovery and operations

```bash
az vm list --show-details --output table
az vm list-sizes --location eastus --output table
az vm get-instance-view --resource-group <RG> --name <VM>
az vm run-command list --resource-group <RG> --vm-name <VM>
```

Use Azure Bastion or just-in-time access where appropriate; avoid exposing SSH/RDP broadly. Prefer Azure AD/Entra login and managed identity where supported. Keep OS patching, backup and monitoring in the operational design.

## Build exercise

Deploy a Linux VM into a private subnet, enable managed identity, use Bastion or Run Command for administration, send diagnostics to Log Analytics, and document patch and backup policy.

## VM Scale Sets

Understand uniform/flexible orchestration, autoscale metrics, rolling upgrades, health probes, instance repair and zone distribution.

## Operations checklist

Capacity/quota, boot diagnostics, serial console, disk encryption, patch compliance, backup, extensions, agent health, NSG and route validation.

## Official references

- [Linux VMs](https://learn.microsoft.com/azure/virtual-machines/linux/overview)
- [Virtual Machine Scale Sets](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
- [Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-overview)
