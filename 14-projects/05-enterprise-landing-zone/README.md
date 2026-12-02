# Project 5 — Enterprise landing zone and governance

## Architecture
Management-group hierarchy, platform subscriptions for connectivity/management/security, application landing zones, centralized logging, policy initiatives, RBAC, network hub and controlled subscription vending.

## Build sequence
1. Document organization, compliance, regions and environment boundaries.
2. Design management groups and subscription placement.
3. Define policy initiatives for allowed locations, tags and diagnostics.
4. Create role matrix and privileged-access process.
5. Design hub-spoke connectivity and centralized DNS/egress.
6. Configure activity/diagnostic log centralization.
7. Add policy-as-code, change approval and exception workflow.

## Validation
Test policy compliance on sample resources, verify inherited RBAC, confirm diagnostic ingestion and prove exceptions are time-bound and approved.

## Safety
Start in audit mode and a test management group. Do not apply deny policies broadly until impact analysis and rollback are approved.
