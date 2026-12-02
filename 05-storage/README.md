# 05 — Azure storage

## Services

Storage accounts expose Blob, Files, Queues and Tables. Understand account kinds, performance tiers, redundancy (LRS/ZRS/GRS/GZRS), lifecycle policies, versioning, soft delete, immutability, encryption and private networking.

## Blob CLI lab

```bash
az storage account list --output table
az storage container list --account-name <ACCOUNT> --auth-mode login --output table
az storage blob list --account-name <ACCOUNT> --container-name <CONTAINER> --auth-mode login --output table
```

Use Entra ID authorization where possible. Avoid embedding account keys in scripts or source control. SAS tokens should be narrowly scoped, short-lived and protected like credentials.

## Architecture decisions

- Hot/cool/cold/archive access patterns and rehydration delay/cost
- Object replication and redundancy versus backup
- Private endpoints and private DNS
- Shared access signatures versus RBAC
- Lifecycle deletion and legal hold / immutability requirements

## Exercises

1. Design private Blob access for an application.
2. Configure lifecycle management for sample data.
3. Compare ZRS and GZRS recovery characteristics.
4. Test soft delete/version restore in a sandbox.

## Cleanup

Check containers, snapshots, versions, soft-deleted data, private endpoints and retained data before deleting an account.

## Official references

- [Storage overview](https://learn.microsoft.com/azure/storage/common/storage-introduction)
- [Blob storage](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction)
- [Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
