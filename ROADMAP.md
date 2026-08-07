# Roadmap

This roadmap tracks the Shipments API within Sprint 3 of the RouteBox platform build-out, alongside the platform-level roadmap.

## Current State (Sprint 3)
- Public REST API for shipment create, read, and update
- Webhook receiver for customer integration callbacks
- Health and readiness endpoints for orchestration
- SQS integration with the Route Optimizer
- Internal legacy export endpoint for the data team's warehouse sync

## In Progress
- Migration path evaluation: ECS (current) versus the Kubernetes manifests in helm/ and k8s/
- Documentation standardization across all RouteBox repositories

## Planned
- Add authentication to internal-only endpoints, including /internal/legacy-export
- Add idempotency handling to webhook processing so retried callbacks are not processed twice
- Speed up the integration test suite (currently around 4 minutes)
- Formalize the schema-ownership boundary with the Operations Console, ideally with technical enforcement rather than convention alone
- Consistent async/await usage across the codebase

## Longer Term
- Contribute to the platform-wide routebox-platform documentation repository once all RouteBox services are in place
- Evaluate splitting /internal/legacy-export into a dedicated, properly authenticated data-export service
