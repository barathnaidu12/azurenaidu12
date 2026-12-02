# 08 — Containers and AKS

## Container workflow

Build immutable images, scan them, tag by digest, store in Azure Container Registry (ACR), and deploy through a controlled pipeline. Avoid mutable `latest` tags for production releases.

## AKS concepts

Control plane, node pools, availability zones, CNI/networking, ingress, workload identity, Azure Policy for Kubernetes, autoscaling, upgrades, secrets integration, monitoring and backup.

## Discovery

```bash
az acr list --output table
az aks list --output table
az aks show --resource-group <RG> --name <CLUSTER> --output table
kubectl get nodes -o wide
kubectl get pods -A
```

Only obtain cluster credentials after confirming the intended subscription, resource group and cluster. Protect kubeconfig and avoid cluster-admin for routine workloads.

## Production readiness

Private cluster decision, API server access, node image upgrades, supported Kubernetes version, Pod disruption budgets, requests/limits, network policies, workload identity, secret rotation, ingress TLS, observability and tested restore strategy.

## Exercises

1. Build and push an app image to ACR.
2. Deploy a stateless app to AKS with probes and resource limits.
3. Configure workload identity to access Blob Storage.
4. Perform a controlled node-pool upgrade in a sandbox.

## Official references

- [AKS documentation](https://learn.microsoft.com/azure/aks/)
- [ACR documentation](https://learn.microsoft.com/azure/container-registry/)
- [AKS baseline architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/containers/aks/baseline-aks)
