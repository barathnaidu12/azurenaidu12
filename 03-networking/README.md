# 03 — Azure networking

## Core building blocks

VNets, address spaces, subnets, NSGs, route tables, service endpoints, private endpoints, VNet peering, VPN Gateway, ExpressRoute, Azure Firewall, NAT Gateway, Load Balancer, Application Gateway/WAF, Front Door and DNS.

## Design principles

- Plan non-overlapping CIDRs across on-premises, peered networks and cloud environments.
- Segment by workload and trust boundary; NSGs are stateful.
- Prefer private endpoints for supported PaaS services when private access is required.
- VNet peering is not transitive by default.
- User-defined routes and appliance paths can create asymmetric routing.
- Distinguish regional VNet connectivity from global connectivity and edge delivery.

## CLI discovery

```bash
az network vnet list --output table
az network nsg list --output table
az network route-table list --output table
az network private-endpoint list --output table
az network watcher list --output table
```

## Lab design

Create a VNet with web, application and data subnets. Attach NSGs with explicit inbound rules; deny direct internet access to data tier. Add a private endpoint for a supported storage service and configure private DNS. Validate name resolution and effective routes before deploying an application.

## Troubleshooting

Use Network Watcher connection troubleshoot, IP flow verify, next hop, packet capture and topology. Check DNS resolution, NSG effective rules, UDRs, peering flags, firewall logs and service health.

## Exercises

1. Design hub-and-spoke topology with centralized egress.
2. Compare VPN Gateway and ExpressRoute.
3. Trace a packet from internet ingress to a private VM.
4. Diagnose private endpoint DNS failure.

## Official references

- [Virtual Network](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)
- [Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-monitoring-overview)
- [Private Link](https://learn.microsoft.com/azure/private-link/private-link-overview)
