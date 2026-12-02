# 10 — Monitoring and logging

## Azure Monitor model

Metrics, platform/resource logs, Activity Log, Log Analytics workspaces, Application Insights, alerts, action groups, workbooks and managed Prometheus/Grafana integrations.

## KQL starter queries

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| project TimeGenerated, Caller, OperationNameValue, ActivityStatusValue, ResourceGroup
| order by TimeGenerated desc
```

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastSeen=max(TimeGenerated) by Computer
| order by LastSeen asc
```

Table availability and schema depend on configured data sources and agents; verify before relying on a query.

## CLI discovery

```bash
az monitor metrics list-definitions --resource <RESOURCE_ID>
az monitor diagnostic-settings list --resource <RESOURCE_ID>
az monitor alert list --resource-group <RG> --output table
az monitor log-analytics workspace list --resource-group <RG> --output table
```

## Alert design

Define symptom-based signals, thresholds, evaluation windows, severity, action groups, suppression, ownership and runbooks. Avoid noisy alerts; measure detection and response time.

## Exercises

1. Send VM diagnostics to Log Analytics and build a workbook.
2. Create an availability alert with an action group.
3. Write KQL for failed sign-ins or resource changes using the correct source tables.
4. Define SLOs and an incident runbook.

## Official references

- [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Log Analytics and KQL](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview)
- [Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
