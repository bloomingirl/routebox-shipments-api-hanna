# Contributing

## Workflow
1. Create a feature branch: git checkout -b feature/short-description
2. Run the service locally with docker compose up
3. Add or update tests in test/ and run npm test
4. Lint with npm run lint (npm run lint:fix for autofixable issues)
5. Open a pull request; the Jenkins pipeline runs the test suite and a build before it can merge
6. A push to main deploys to dev automatically; staging and prod require manual approval in Jenkins

## Code Standards
- Match the existing layer separation: routes handle HTTP, services hold business logic, db handles persistence
- New code should use async/await; fix callback-style code on touch rather than leaving it as-is
- Document new environment variables in src/config.js and in the README's Configuration section
- Don't widen the schema-ownership boundary with the Operations Console without updating routebox-db-migrations/docs/schema-ownership.md

## Tests
The suite uses Jest and spins up a real Postgres instance for integration tests, so it is slower than a typical unit-test-only suite (roughly 4 minutes). Run npm run test:unit if you only need the faster unit tests while iterating.

## Reporting Issues
Open a GitHub Issue with steps to reproduce, expected versus actual behavior, and relevant log output. For anything touching /internal/legacy-export, coordinate with the data team before making changes.
