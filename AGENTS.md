# infra-monitoring-kuma Agent Guide

Self-hosted Uptime Kuma service running on Cloud Run (`uptime-kuma-v2`) with Cloud SQL MySQL (`monitoring-db-v2`) persistence in `zfnd-prod-services` (and dev equivalents in `zfnd-dev-services`).

## Control-Plane Boundary

- **`ZcashFoundation/zf-platform` (`tofu/services/`)**: Owns Cloud SQL (`monitoring-db-v2`), load balancer, NEGs, Secret Manager secret containers, and service IAM.
- **`ZcashFoundation/zfnd-gcp-foundation`**: Owns project containers, Shared VPC (`zfnd-prod-net-0`, `zfnd-dev-net-0`), and WIF providers/service accounts.
- This repository builds the container image, deploys Cloud Run revisions, and applies `kuma-config/kuma.yaml`.

## Rules

- Keep live `-v2` Cloud Run/Cloud SQL names unchanged unless planning an explicit migration.
- Never commit secrets or credentials; read them from Secret Manager or GitHub Environment secrets.
- Use Conventional Commits without `Co-Authored-By` trailers or tool attribution footers.
