# Project 4 — Production-minded AKS platform

## Architecture

Private or access-restricted AKS cluster, separate system/user node pools, ACR, workload identity, ingress controller, Key Vault integration, Azure Monitor and GitOps or pipeline-driven deployment.

## Build sequence

1. Plan CIDRs, DNS, cluster version and node capacity.
2. Create ACR and AKS with supported identity/network configuration.
3. Configure workload identity and minimum-scope permissions.
4. Deploy sample service with requests/limits, probes and PDB.
5. Configure ingress TLS, network policy and observability.
6. Test autoscaling, node upgrade and workload disruption.
7. Document backup/recovery boundaries and upgrade cadence.

## Validation

Verify image pull, identity token exchange, pod-to-service connectivity, DNS, ingress, logs, alerts and controlled node-pool upgrade. Record Kubernetes and node image versions.

## Cost/security

AKS control-plane tier, nodes, disks, load balancers, NAT, egress, monitoring and idle capacity all affect cost. Protect API access, secrets, supply chain and cluster RBAC.
