# Project 2 — Serverless order processing

## Architecture

API Management or HTTP-triggered Azure Functions → validation/idempotency layer → Service Bus queue/topic → worker Function → Cosmos DB or Azure SQL. Add dead-letter handling, retry policies, Application Insights and alerts.

## Build sequence

1. Define order schema, idempotency key and API contract.
2. Create queue/topic and dead-letter strategy.
3. Deploy API and worker Functions using managed identity.
4. Grant data-plane permissions at minimum required scope.
5. Persist order state and deduplicate retries.
6. Configure telemetry, dashboards and alerting.
7. Add CI/CD with tests and staged deployment.

## Validation

Submit valid/invalid orders, duplicate requests, transient downstream failure and poison messages. Confirm exactly-once effects are achieved through idempotent processing—not assumed from queue delivery semantics.

## Security/cost

Authenticate API clients, validate input, protect secrets, restrict network paths and cap concurrency. Monitor Function executions, Service Bus tier/operations, database throughput and log ingestion.
