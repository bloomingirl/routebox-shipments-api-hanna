# Deployment Guide

## Local Development
docker compose up

This brings up Postgres, with the schema from routebox-db-migrations applied, and the service on localhost:3000.

## CI/CD Pipeline
Deploys run through Jenkins, using the shared routebox-jenkins library. The pipeline:
1. Checks out the code and captures the git SHA
2. Runs the test suite against a real Postgres instance in Docker Compose
3. Builds the image and pushes it to ECR, tagged with the git SHA
4. Deploys to dev automatically on a push to main
5. Requires manual approval in Jenkins to promote to staging
6. Requires a second manual approval to promote to production

## Image Tags
Images are tagged with the git SHA. Tags are mutable in this org, so an existing v1.x tag should never be rebuilt or overwritten for a hotfix; cut a new tag instead.

## Kubernetes Migration
The helm/ and k8s/ directories contain manifests for a Kubernetes-based deployment path that exists alongside the current ECS path. Until the migration is finalized, treat the Jenkins-to-ECS pipeline as the source of truth for production deploys.

## Rolling Back
Redeploy the previous known-good image tag through the Jenkins pipeline, or revert the merge commit on main and let the pipeline redeploy automatically to dev before promoting through staging and prod as usual.
