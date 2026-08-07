# State and Data Management

## Overview
The Shipments API application tier is stateless. There is no in-memory session state and no server-side sticky sessions; every request can be handled by any running task. The only durable state is the shared PostgreSQL instance.

## Tables Owned by This Service
- shipments
- shipment_events
- shipment_status_history

Migrations for these tables live in routebox-db-migrations, not in this repository.

## Tables Read, Not Owned
This service reads users, accounts, and tenants, which are owned by the Operations Console. There is no database-level enforcement of this boundary; it is a documented convention in routebox-db-migrations/docs/schema-ownership.md. Changing the shape of those tables requires coordinating with the Operations Console team first.

## Request-Level State
- Authentication uses JWTs; there is no server-side session store
- The webhook receiver does not currently track delivery state for deduplication, so retried callbacks from customers are processed again. This is treated as intentional at-least-once delivery rather than an oversight, but it means callers should design for idempotency on their end
- The /internal/legacy-export endpoint streams directly from the database and does not checkpoint or resume; a failed export must be re-run from the start

## Consistency Considerations
Because multiple services read and write around the same Postgres instance without a shared transaction boundary, there is no strong consistency guarantee across services. Downstream consumers (the Route Optimizer via SQS, the data team via the export endpoint) should expect eventual, not immediate, consistency with the Shipments API's write path.
