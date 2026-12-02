# 06 — Azure databases

## Service selection

- Azure SQL Database: managed relational database with database-level PaaS operations.
- Azure SQL Managed Instance: broader SQL Server compatibility and instance-level features.
- Azure Database for PostgreSQL: managed PostgreSQL service.
- Azure Cosmos DB: globally distributed NoSQL database with multiple APIs and consistency options.

Choose based on data model, compatibility, latency, consistency, availability, recovery, compliance and cost.

## Operational concerns

Private connectivity, Entra authentication, least privilege, encryption, auditing, backups, point-in-time restore, geo-recovery, maintenance windows, connection pooling, query performance and capacity.

## CLI discovery

```bash
az sql server list --output table
az sql db list --resource-group <RG> --server <SERVER> --output table
az postgres flexible-server list --resource-group <RG> --output table
az cosmosdb list --resource-group <RG> --output table
```

## Exercises

1. Design a private Azure SQL deployment for a three-tier application.
2. Compare PITR and geo-restore.
3. Explain Cosmos DB partition-key design and RU/s.
4. Create a database access matrix and backup test plan.

Do not put passwords or connection strings in repository examples. Use Key Vault references or managed identity where supported.

## Official references

- [Azure SQL](https://learn.microsoft.com/azure/azure-sql/)
- [Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/)
- [Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/introduction)
