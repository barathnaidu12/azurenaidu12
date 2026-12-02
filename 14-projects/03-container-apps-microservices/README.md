# Project 3 — Container Apps microservices

## Architecture

Azure Container Registry → Azure Container Apps environment → frontend and backend services, with internal ingress for service-to-service calls, managed identity, Key Vault, autoscaling and Application Insights/Log Analytics.

## Build sequence

1. Containerize two small services with health endpoints.
2. Build and scan images; push immutable tags/digests to ACR.
3. Create Container Apps environment and deploy services.
4. Configure ingress, secrets integration and managed identity.
5. Add scale rules and resource limits.
6. Deploy revisions and test traffic splitting/rollback.
7. Automate build and release with OIDC.

## Validation

Test health probes, internal-only service access, scale-out, failed revision rollback, image pull permissions and log correlation.

## Security/cost

Use least-privilege ACR pulls, no embedded credentials, restricted ingress and controlled egress. Track replicas, CPU/memory, registry storage, logs and networking.
