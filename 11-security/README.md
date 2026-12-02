# 11 — Azure security operations

## Security services

Microsoft Defender for Cloud, Microsoft Sentinel, Key Vault, Microsoft Entra ID Protection, Azure Firewall, DDoS Protection, WAF, vulnerability assessment and Azure Policy security initiatives.

## Security baseline

- Entra MFA and Conditional Access with emergency access accounts
- Least-privilege RBAC and privileged identity management
- Managed identities; no credentials in source control
- Key Vault access controls, rotation and diagnostic logging
- Private endpoints and restricted management access
- Defender plans selected according to workload and risk
- Centralized logs, alert triage and incident response playbooks
- Backup protection and recovery validation

## Key Vault discovery

```bash
az keyvault list --output table
az keyvault show --name <VAULT> --query properties.enableRbacAuthorization
az keyvault network-rule list --name <VAULT>
```

Do not list or print secret values into terminal logs, screenshots or CI output. Access policies and RBAC models differ; know which model is enabled.

## Sentinel workflow

Understand data connectors, analytics rules, incidents, hunting, workbooks, automation rules and Logic Apps playbooks. Validate connector health and data ingestion before treating absence of alerts as absence of threats.

## Exercises

1. Threat-model a public web application with private data tier.
2. Build a Key Vault access matrix and rotation plan.
3. Write an incident playbook for suspicious privileged role assignment.
4. Map Defender findings to remediation and verification evidence.

## Official references

- [Defender for Cloud](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/overview)
- [Key Vault](https://learn.microsoft.com/azure/key-vault/general/overview)
