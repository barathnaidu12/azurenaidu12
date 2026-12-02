# Service chapter template

## Purpose and use cases
Explain what the service solves, when to use it, and when not to use it.

## Architecture
Describe control plane/data plane, dependencies, trust boundaries, regional scope and failure domains. Add a Mermaid diagram where useful.

## Core concepts
Define key resources, limits, SKU/tier choices, availability and lifecycle.

## Prerequisites and safety
Specify subscription permissions, region, quotas, estimated cost drivers, data classification and cleanup risks.

## CLI lab
1. Authenticate with `az login` (use device code only where appropriate).
2. Set the intended subscription explicitly: `az account set --subscription <SUBSCRIPTION_ID>`.
3. Discover existing resources before changing anything.
4. Create resources with unique names and tags.
5. Validate outputs and expected state.
6. Remove only resources created by this lab.

Include expected output shape, not fabricated live output.

## Terraform / Bicep
Provide a minimal example, pin tool/provider versions, validate/plan/what-if, explain state and drift, and include teardown.

## Security checklist
Identity, least privilege, network exposure, encryption, secrets, logging and policy.

## Operations and troubleshooting
Common symptoms, diagnostic commands, logs, metrics, alerts, rollback and escalation.

## Cost and cleanup
Identify billable resources, data/egress charges, retention and residual-resource checks.

## Validation record
Record date, CLI/provider versions, region, test steps, pass/fail, evidence link and cleanup result.

## Official references
Link to current Microsoft Learn and provider documentation.
