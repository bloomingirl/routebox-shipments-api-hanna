# routebox-shipments-api

## Overview
The Shipments API is the customer-facing REST service for the RouteBox logistics platform. It owns the shipment lifecycle - creation, reads, updates, and webhook delivery to customer systems - and is the system most other RouteBox services and the data team depend on for shipment data. It exists so shipment state has a single, authoritative entry point instead of every service writing to the database directly.

---

## RouteBox Platform

This repository is one component of the RouteBox platform.

The platform is split across five repositories:

- **[routebox-infra-tf-hanna](https://github.com/hannamarusych/routebox-infra-tf-hanna)** — AWS infrastructure-as-code with Terraform: modular resources, environment separation, and state management.
- **[routebox-shipments-api-hanna](https://github.com/hannamarusych/routebox-shipments-api-hanna)** — customer-facing REST service that owns the shipment lifecycle (create, read, update, webhook delivery). *(this repository)*
- **[routebox-tracking-events-hanna](https://github.com/hannamarusych/routebox-tracking-events-hanna)** — carrier webhook ingestion service that validates, deduplicates, and persists status events from UPS, FedEx, DHL, USPS, and regional carriers.
- **[routebox-route-optimizer-hanna](https://github.com/hannamarusych/routebox-route-optimizer-hanna)** — queue-driven route-calculation worker that solves multi-stop vehicle routing with Google OR-Tools as a horizontally scalable background process.
- **[routebox-ops-console-hanna](https://github.com/hannamarusych/routebox-ops-console-hanna)** — internal admin dashboard (Rails) for support, billing, and operations staff to manage tenants and investigate shipments.

---

## Key Highlights
- RESTful API built with Node.js and Express
- PostgreSQL persistence, shared with other RouteBox services
- Event-driven integration with the Route Optimizer via AWS SQS
- Containerized with Docker, deployed to ECS through a Jenkins pipeline
- Health and readiness endpoints for orchestration and monitoring
- Known issues and open security findings tracked transparently rather than hidden

---

## Architecture
(diagram - a platform-level service diagram lives in diagrams/)

This service runs as an ECS task inside the private subnets of the RouteBox VPC provisioned by routebox-infra-tf-hanna, behind the shared Application Load Balancer. It is one of four services that make up the platform:

- Shipments API (this repo) - shipment lifecycle, the platform's primary write path
- Tracking Events (routebox-tracking-events-hanna) - consumes shipment events for real-time tracking
- Route Optimizer (routebox-route-optimizer-hanna) - consumes SQS messages published by this service to calculate routes
- Operations Console (routebox-ops-console-hanna) - reads shipment data for admin dashboards, and owns the users, accounts, and tenants tables this service reads from

For the full platform architecture and how these services relate, see routebox-platform-docs, and going forward, the planned routebox-platform repository.

---

## Technology Stack
- Node.js 18, Express
- PostgreSQL via pg, shared instance provisioned by the infrastructure repo
- AWS SQS for asynchronous route-calculation requests
- Docker, Jenkins (shared library routebox-jenkins), Amazon ECS
- Winston for logging, JWT for internal auth

---

## Role in the Platform
This is the primary write path for shipment data in RouteBox. Customers and internal tools create and update shipments here, and the resulting events and status changes ripple out to the rest of the platform: the Route Optimizer picks up new shipments from SQS to calculate routes, and the Operations Console and data team read from the shipment tables this service owns.

## Service Communication
- Publishes to an SQS queue consumed by the Route Optimizer service
- Reads shared tables owned by the Operations Console (users, accounts, tenants) - there is no technical enforcement of this boundary, only a documented convention (see routebox-db-migrations/docs/schema-ownership.md)
- Exposes /internal/legacy-export for the data team's nightly warehouse sync

## What This Service Does
- Public REST API for shipment create / read / update (/v1/shipments/*)
- Webhook receiver for customer integration callbacks (/v1/webhooks/*)
- Health and readiness endpoints (/healthz, /readyz)
- An internal endpoint, /internal/legacy-export, used by the data team for warehouse syncing (see Known Issues)

## Repo Layout
- src/routes/ - Express route handlers
- src/services/ - business logic
- src/db/ - database access layer
- src/middleware/ - request middleware (auth, validation, logging)
- src/index.js - service entrypoint
- test/ - unit and integration tests
- Dockerfile - container build
- docker-compose.yml - local dev environment (service + Postgres)
- Jenkinsfile - CI/CD pipeline via the routebox-jenkins shared library
- helm/, k8s/ - Kubernetes manifests, in progress alongside the existing ECS deployment path

## Running Locally
`docker compose up`

This brings up Postgres, with the schema from routebox-db-migrations applied, and the service on localhost:3000.

## Deploys
CI/CD runs through Jenkins. The Jenkinsfile imports the shared library from routebox-jenkins and calls buildAndPushImage and deployToEcs. A push to main deploys to dev; tagged releases (v*) progress through staging and production behind manual approval gates.

The image is tagged with the git SHA and pushed to ECR. Tags are mutable in this org, so existing v1.x tags should never be overwritten by a hotfix build.

## Monitoring
- /healthz and /readyz are used by ECS for task health and by the load balancer for routing decisions
- Structured logs via Winston, shipped to CloudWatch through the observability module in routebox-infra-tf-hanna
- Deploy status for each environment is posted to Slack directly from the Jenkins pipeline

## Database
This service connects to the shared Postgres instance and writes to shipments, shipment_events, and shipment_status_history. It reads from tables owned by the Operations Console (users, accounts, tenants); that boundary is a documented convention rather than an enforced one - see routebox-db-migrations/docs/schema-ownership.md.

## /internal/legacy-export
This endpoint isn't part of the public API surface. It streams a flattened, CSV view of shipment data that the data team relies on for nightly warehouse syncs, and it bypasses the normal request-validation path. It's reachable only from inside the VPC, but it is currently unauthenticated within the VPC - this is an open, tracked finding from a security review rather than an oversight we're unaware of. Removing or changing it requires coordinating with the data team first; the last attempt to clean it up broke the warehouse sync for two days.

## Configuration
Environment variables, defined in src/config.js. The ones most worth knowing:
- DATABASE_URL - connection string, pulled from Secrets Manager at boot
- SQS_QUEUE_URL - destination for route-calculation requests
- LOG_LEVEL - defaults to info
- LEGACY_EXPORT_ENABLED - toggles the /internal/legacy-export endpoint, defaults to true in all environments

## Known Issues
- The test suite is slow (about 4 minutes), mostly from integration tests that spin up a real Postgres instance
- The webhook receiver doesn't dedupe; retried customer callbacks are processed more than once. This is treated as intentional at-least-once delivery, not purely a bug
- The codebase mixes async/await and callback style from before a consistency push - fixed on touch, not in bulk
- See docs/TROUBLESHOOTING.md for operational issues and their workarounds

---

For the full platform picture, including overall architecture, deployment flow, and how this service fits with the others, see routebox-platform-docs, and going forward, the routebox-platform repository.
