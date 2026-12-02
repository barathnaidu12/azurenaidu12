# Azure repository expansion roadmap

## Authored baseline
- [x] Repository overview and learning path
- [x] Service chapter template and verification ledger
- [x] Foundations, identity/governance, networking, compute and storage
- [x] Databases, application platform, containers/AKS and DevOps/IaC
- [x] Monitoring, security, resilience/FinOps and interview preparation
- [x] Seven portfolio project guides

## Remaining quality and implementation work
- [ ] Deepen chapters with tested CLI walkthroughs and complete Terraform/Bicep implementations.
- [ ] Review service/SKU/region availability and time-sensitive assumptions against official docs.
- [ ] Add architecture diagrams, threat models and failure-mode exercises.
- [ ] Build all seven projects in a sandbox subscription.
- [ ] Run formatting, Terraform init/validate/plan and Bicep build/what-if in a controlled environment.
- [ ] Verify security controls, monitoring, recovery and teardown.
- [ ] Record versions, evidence and measured outcomes in docs/VERIFICATION.md.

## Verification policy
A checked box in authored baseline means content exists, not that it has been deployed. Keep implementation and sandbox-verification tasks open until reproducible evidence exists. Never commit credentials, subscription secrets, Terraform state or unredacted operational logs.
