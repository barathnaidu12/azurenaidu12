# 09 — DevOps and Infrastructure as Code

## Toolchain

Azure DevOps Repos/Pipelines/Artifacts/Boards, GitHub Actions, Terraform AzureRM provider, Bicep, Azure CLI and PowerShell. Use source control, code review, environment approvals and reproducible builds.

## Terraform workflow

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
# Apply only after reviewing the plan and obtaining required approval:
terraform apply tfplan
```

Pin Terraform and provider versions. Protect remote state with restricted access, encryption, locking and recovery. Never commit state or plan files. Separate environments and identities; avoid sharing production credentials with pull-request jobs.

## Bicep workflow

```bash
az bicep version
az bicep build --file main.bicep
az deployment group what-if --resource-group <RG> --template-file main.bicep
az deployment group validate --resource-group <RG> --template-file main.bicep
```

## CI/CD security

Prefer OIDC/workload identity federation instead of client secrets. Use least-privilege deployment identities, protected environments, artifact provenance, dependency scanning, secret scanning and approvals for production. Do not expose secrets to untrusted fork workflows.

## Exercises

1. Create a reusable Terraform module and remote state design.
2. Write Bicep for a tagged resource group and storage account.
3. Build a CI pipeline with fmt, validate, plan/what-if and approval gate.
4. Deploy with OIDC and document trust conditions.

## Official references

- [Terraform on Azure](https://learn.microsoft.com/azure/developer/terraform/)
- [Bicep](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)
- [Azure Pipelines](https://learn.microsoft.com/azure/devops/pipelines/)
- [GitHub Actions for Azure](https://learn.microsoft.com/azure/developer/github/github-actions)
