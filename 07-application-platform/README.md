# 07 — Azure application platform

## Services

App Service, Azure Functions, Container Apps, API Management, Static Web Apps and Front Door. Compare runtime support, scaling model, networking, cold start, deployment slots, ingress and operational ownership.

## App Service workflow

```bash
az webapp list --output table
az webapp config appsettings list --resource-group <RG> --name <APP>
az webapp log tail --resource-group <RG> --name <APP>
az webapp deployment slot list --resource-group <RG> --name <APP>
```

Treat app settings as sensitive when they contain secrets. Use Key Vault references and managed identity. Use deployment slots and health checks for controlled releases; validate swap behavior and warm-up.

## Functions

Understand triggers, bindings, hosting plans, scaling, durable workflows, retry behavior, idempotency and poison-message handling.

## API Management

Design authentication, quotas, rate limits, versioning, backend policies, certificates, private networking and diagnostics.

## Exercises

1. Deploy a web API with a staging slot and rollback.
2. Build an event-triggered function with idempotent processing.
3. Put API Management in front of a backend and apply rate limiting.

## Official references

- [App Service](https://learn.microsoft.com/azure/app-service/overview)
- [Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-overview)
- [Container Apps](https://learn.microsoft.com/azure/container-apps/overview)
- [API Management](https://learn.microsoft.com/azure/api-management/api-management-key-concepts)
