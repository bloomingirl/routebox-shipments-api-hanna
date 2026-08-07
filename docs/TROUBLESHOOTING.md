# Troubleshooting

## Integration Tests Are Slow
The suite spins up a real Postgres instance and takes around 4 minutes to run. Use npm run test:unit for a faster, unit-only run while iterating locally; run the full suite before opening a pull request.

## Duplicate Webhook Processing
The webhook receiver does not dedupe retried callbacks, so a customer's retry can result in the same event being processed twice. This is treated as intentional at-least-once delivery. If you see duplicate side effects downstream, check whether the caller is retrying on timeouts rather than treating it purely as a service bug.

## Jenkins Approval Button Doesn't Render
The manual approval step for staging and prod promotion has a known flaky-render issue inherited from the shared routebox-jenkins library. Refresh the pipeline page if the Promote button doesn't appear.

## Local Compose Fails to Start
Confirm no other process is bound to the Postgres or app ports before running docker compose up, and confirm the schema from routebox-db-migrations has been applied if the service fails on startup with a missing-table error.

## Unexpected /internal/legacy-export Behavior
This endpoint bypasses normal request validation and streams data directly, so errors here often surface as malformed CSV rather than a clean HTTP error. Check LEGACY_EXPORT_ENABLED and confirm the request is originating from inside the VPC.

## Don't Overwrite an Existing Image Tag
ECR tags are mutable in this org. If a deploy looks like it shipped the wrong code, check whether a v1.x tag was accidentally rebuilt rather than assuming the pipeline itself is broken.
