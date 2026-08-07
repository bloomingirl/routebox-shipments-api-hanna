# Architecture

## Overview
This document describes the internal design of the Shipments API and how it fits into the RouteBox platform's overall architecture.

## Internal Design
- src/index.js wires middleware, routes, and services together
- Layered structure: routes handle HTTP concerns, services hold business logic, db is the data access layer
- Middleware handles authentication (JWT), request validation, and logging
- The application tier is stateless; all durable state lives in the shared PostgreSQL instance

## Request Flow
1. A client or webhook sender calls the shared Application Load Balancer provisioned in routebox-infra-tf-hanna
2. The ALB routes the request to an ECS task running this service in a private subnet
3. The route handler validates the request and calls into the services layer
4. The services layer reads or writes the shared Postgres instance, and for new shipments, publishes a message to the SQS queue consumed by the Route Optimizer
5. A response is returned to the caller; webhook events use at-least-once delivery semantics rather than exactly-once

## Platform Context
This service is one of four in the RouteBox platform: Shipments API (this repo, the primary write path), Tracking Events (real-time event ingestion), Route Optimizer (consumes this service's SQS messages), and Operations Console (admin dashboards, owns shared user/account/tenant data). See routebox-platform-docs, and going forward the routebox-platform repository, for the full cross-service diagram.

## Data Ownership
- Owns: shipments, shipment_events, shipment_status_history
- Reads, but does not own: users, accounts, tenants (owned by the Operations Console)
- This boundary is enforced by convention only, documented in routebox-db-migrations/docs/schema-ownership.md

## Deployment Architecture
- Docker image built and pushed to ECR by the Jenkins pipeline
- Deployed as an ECS service inside the VPC and subnets provisioned by routebox-infra-tf-hanna
- Kubernetes manifests (helm/, k8s/) exist alongside the ECS path as an in-progress migration

## Observability
- Health and readiness endpoints for orchestrator-level checks
- Structured logs via Winston, shipped to CloudWatch
- Slack notifications on deploy success or failure, per environment

## Security Considerations
- Internal-only endpoints are restricted to the VPC at the network layer, but not all of them are authenticated - see the /internal/legacy-export notes in the README, which is a tracked, open finding rather than an unknown gap
- Secrets such as database credentials are pulled from AWS Secrets Manager at boot and are never committed to the repository

## Future Improvements
- Add authentication to internal-only endpoints
- Add idempotency handling to webhook processing
- Speed up the integration test suite
- Resolve the ECS-versus-Kubernetes deployment path

---

Last updated: 2026-08-07
