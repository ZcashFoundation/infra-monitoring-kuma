# infra-monitoring-kuma

Self-hosted Uptime Kuma (`status.zfnd.org`) running on Google Cloud Run with Cloud SQL MySQL persistence and monitors managed as code in `kuma-config/kuma.yaml`.

## Infrastructure Boundary

- Infrastructure resources (Cloud SQL `monitoring-db-v2`, load balancer, NEGs, Secret Manager secret containers, and IAM) are managed separately in internal platform IaC.
- GCP projects, Shared VPCs, and Workload Identity Federation are managed separately in internal foundation IaC.

## Workflows

- `.github/workflows/cd-deploy-to-prod.yml` / `cd-deploy-to-dev.yml`: build the container image and deploy Cloud Run via `sub-cloudrun-deploy.yml`.
- `.github/workflows/cd-apply-kuma-config.yml`: apply `kuma-config/kuma.yaml` monitors to Uptime Kuma.
