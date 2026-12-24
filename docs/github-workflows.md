---
layout: docs
title: "GitHub Workflows"
permalink: /docs/github-workflows/
---

{% raw %}
This page describes the CI/CD workflows for Vigil, which live in `.github/workflows/` in the code repository.

## Current Configuration

The main pipeline, `ci-cd.yml`, is **Continuous Integration** only — it lints, checks, scans, and builds Docker images, but pushes nothing and deploys nowhere. Publishing happens in separate workflows: `release.yml` pushes images to GitHub Container Registry on version tags, `beta.yml` publishes a daily signed beta of `main`, `connectors-live.yml` publishes the connector matrix to this docs site, and `medic-pack-release.yml` publishes GitHub Releases for the Medic pack.

### What Runs Automatically

✅ **On push or pull request to `main` or `release/**`** (plus manual `workflow_dispatch`), with jobs gated to the canonical `Vigil-SOC/vigil` repository, `ci-cd.yml` runs:
- Linting (Python, TypeScript, Dockerfile)
- Security scanning (Bandit, npm audit)
- Docker image building
- Container vulnerability scanning (Trivy)
- A setup-path smoke matrix and a Helm install-schema test
- Generated API type, entity-key agreement, and agent-layer type checks

Note: `ci-cd.yml` does not run unit or integration test suites.

✅ **Result**:
- Checks verify your code
- Docker images are built locally with `:ci` tags only — CI does not push them to GitHub Container Registry
- No deployment

## Workflows

### 1. `ci-cd.yml` - Main CI Pipeline
- **Triggers**: Push or PR to main or `release/**`, manual dispatch
- **Purpose**: Lint, scan, check, and build images
- **Deployment**: Disabled (testing and building only; images are not pushed)

### 2. `release-please.yml` - Automated Release PRs
- **Triggers**: Push to `main` or `release/**`, manual dispatch
- **Purpose**: Open or update a release PR that bumps `VERSION`, `scripts/vigil-support/VERSION`, `infra/helm/vigil/Chart.yaml` (both `appVersion` and `version`, in lockstep), `clients/web/package.json`, `clients/web/package-lock.json`, `clients/desktop/package.json`, `clients/desktop/package-lock.json`, and `clients/claude-code/.claude-plugin/plugin.json`, and updates `CHANGELOG.md`. Versioning is `always-bump-minor`: on `main` a push forces a minor bump and a maintainer merges the standing release PR by hand to cut the release; a patch bump is forced only on `release/*` branches; manual dispatch offers minor/major only. On merge, push the `vX.Y.Z` tag and create the GitHub Release. See [Releasing](/docs/releasing/).
- **Deployment**: None (tagging only — downstream `release.yml` handles image publishing)

### 3. `release.yml` - Tag-Triggered Image Build & Publish
- **Triggers**: Version tags matching `v[0-9]+.[0-9]+.[0-9]+`
- **Purpose**: Build and push the seven Vigil images (`vigil-backend`, `vigil-daemon`, `vigil-agent`, `vigil-mcp-runner`, `vigil-medic`, `vigil-medic-gateway`, `vigil-medic-dockerproxy`) and the `vigil-release` image and the Helm chart to GHCR (the seven images tagged with the semver version, `major.minor` and `sha-*`, plus `latest` and `stable` only when that version is the highest `vX.Y.Z` tag; the `vigil-release` image tagged with the version only), cosign-sign each image, the chart and the release list, check that every image carries a signed SPDX SBOM for amd64 and arm64, smoke-test that they start, and annotate the GitHub Release with the image digests and a support tarball. The GitHub Release object itself is created by `release-please.yml`, not this workflow.
- **Deployment**: None — this workflow publishes images only, it does not deploy.

### 4. `nightly.yml` - Scheduled Security Audit
- **Triggers**: Daily at 2 AM UTC, manual dispatch
- **Purpose**: Run a pip-audit security audit, run the latest beta with no route out and fail on any call out, and notify on failure
- **Deployment**: None

### 5. `connectors-live.yml` - Live Connector Checks
- **Triggers**: Mondays at 6 AM UTC, manual dispatch
- **Purpose**: Run each connector in `mcp-config.json` that can be run for free against a real instance — self-hosted backends in Docker, keyless servers, and free vendor tiers — and merge the results into the connector matrix (job summary and `connector-matrix` artifact). Vendor-tier probes read `LIVE_*` repository secrets (e.g. `LIVE_SHODAN_API_KEY`, `LIVE_OKTA_API_TOKEN`); a probe whose secret is unset reports "not configured". `tests/live/ACCOUNTS.md` lists the accounts and secret names.
- **Deployment**: Runs on `main` publish the matrix to `_data/connector_matrix.json` in this site, which renders the status table on the [Integrations](/docs/integrations/) page. Publishing happens only on main and only when all four report files (live-search-backends.json, live-opencti.json, live-local.json, live-free-tier.json) are present; runs on other branches publish nothing.

### 6. `helm-chart.yml` - Helm Chart Checks
- **Triggers**: Push to `main` or `release/**`, or PR, touching `infra/helm/**`, `infra/database/init/**`, `infra/docker/bifrost/**`, the Compose files or the workflow itself
- **Purpose**: Check the Helm chart under `infra/helm/`
- **Deployment**: None

### 7. `erasure-nightly.yml` - Nightly Erasure Test
- **Triggers**: Daily at 5 AM UTC, manual dispatch
- **Purpose**: Verify parallel principal erasures across two backend replicas lose no IDs
- **Deployment**: None

### 8. `medic.yml` - Medic CI
- **Triggers**: Push or PR touching Medic paths
- **Purpose**: Run Medic's own lint and gates, separate from `ci-cd.yml`
- **Deployment**: None

### 9. `medic-helm.yml` - Medic Helm Checks
- **Triggers**: Push or PR touching Medic Helm paths
- **Purpose**: Render-test Medic's Helm isolation and run it live on kind, with and without a NetworkPolicy controller
- **Deployment**: None

### 10. `medic-bundled-check.yml` - Medic Bundled Pack Check
- **Triggers**: Pull requests to `main`
- **Purpose**: Verify the bundled Medic pack file matches the medic-core Release asset byte for byte
- **Deployment**: None

### 11. `medic-bundled-ratchet.yml` - Medic Bundled Pack Freshness
- **Triggers**: Pull requests to `main` touching the pack or version paths
- **Purpose**: Fail a release whose bundled Medic pack is stale for its `VERSION` or near expiry
- **Deployment**: None

### 12. `medic-nightly.yml` - Medic Nightly Evaluation
- **Triggers**: Daily at 3:30 AM UTC, manual dispatch
- **Purpose**: Run Medic's evaluation suites on Compose and on Helm/kind and upload the metrics artifact
- **Deployment**: None

### 13. `medic-pack-refresh.yml` - Medic Pack Refresh
- **Triggers**: Daily at 6:17 AM UTC, manual dispatch
- **Purpose**: Daily, run `medic-pack-release.yml`; a bundled pack within 75 days of expiry counts as at least a PATCH and opens or updates the rolling medic-core release PR
- **Deployment**: None (opens a PR; it never pushes to `main`)

### 14. `medic-pack-release.yml` - Medic Pack Release
- **Triggers**: Push to main changing files under services/medic/packs/medic-core/**, manual dispatch
- **Purpose**: Release medic-core through one rolling release PR; merging it is the release, after which this workflow tags it `medic-core-v<version>` and publishes a GitHub Release carrying the file and its SHA-256
- **Deployment**: None (publishes a GitHub Release and opens a PR; it never pushes to `main`)

### 15. `backport.yml` - Backport Fixes to the Release Branch
- **Triggers**: A merged PR to main carrying the backport label (closed after merge, or labelled after merging)
- **Purpose**: Cherry-pick a merged fix labelled `backport` onto the current `release/X.Y.x` branch and open a copy PR
- **Deployment**: None

### 16. `beta.yml` - Daily Beta Images
- **Triggers**: Daily at 6 AM UTC, manual dispatch
- **Purpose**: Build the seven images, the Helm chart and the release list via `build-images.yml` (channel `beta`), cosign-sign them and check each image's signed SPDX SBOMs, and publish them tagged `<next-minor>.0-beta.<date>.<run>` plus a moving `beta` tag (never `latest`/`stable`/`X.Y`/`sha-`); skipped when `main`'s head is unchanged or CI is not green
- **Deployment**: None (publishes images only)

### 17. `beta-cleanup.yml` - Beta Image Cleanup
- **Triggers**: Weekly (Sundays)
- **Purpose**: Delete beta images older than 14 days from GHCR (the seven images, the chart and `vigil-release`), without touching stable images, the image the `beta` tag points to, or the newest beta of a package with no `beta` tag
- **Deployment**: None

### 18. `build-images.yml` - Reusable Image Build
- **Triggers**: Called by other workflows (`workflow_call`) only
- **Purpose**: Build and push the seven Vigil images for both platforms, smoke-test them, then publish the Helm chart and the `vigil-release` list; used by `release.yml` (channel `stable`) and `beta.yml` (channel `beta`) so the two builds cannot drift apart
- **Deployment**: None

### 19. `release-branch.yml` - Release Branch Creation
- **Triggers**: Push of a `vX.Y.0` tag
- **Purpose**: Create exactly one `release/X.Y.x` branch at each minor tag and delete all other `release/*` branches
- **Deployment**: None

### 20. `release-guard.yml` - Fix-Release Guard
- **Triggers**: Pull requests into `release/**`
- **Purpose**: Fail a fix-release PR that touches `core/upgrade/versions/` or `core/upgrade/head_schema.json` (no migration or schema change in a fix release), that changes more than 300 lines, or that adds a conflict-marker line
- **Deployment**: None

### 21. `scale-weekly.yml` - Weekly Scale Run
- **Triggers**: Mondays at 8 AM UTC, manual dispatch
- **Purpose**: Run the `tests/scale/` suite, which measures four scale limits of one install against a real Compose stack, and notify on Slack
- **Deployment**: None

## Secrets and Tokens

Most workflows need no configured secrets, and none use `SSH_PRIVATE_KEY`, VM host variables, or `SENTRY_DSN`. But `GITHUB_TOKEN` is not the only credential in play:

- release-please.yml, connectors-live.yml, kev-refresh.yml, medic-pack-refresh.yml, medic-pack-release.yml and release.yml use a GitHub App token from vars.RELEASE_PLEASE_APP_ID and secrets.RELEASE_PLEASE_PRIVATE_KEY (connectors-live also to publish the connector matrix to this docs site). backport.yml and release-branch.yml also mint the App token.
- `connectors-live.yml` reads `LIVE_*` repository secrets for vendor-tier probes (e.g. `LIVE_SHODAN_API_KEY`, `LIVE_OKTA_API_TOKEN`).
- `nightly.yml`, `connectors-live.yml` and `run-endings-nightly.yml` read `SLACK_WEBHOOK_URL` to notify on failure, when it is configured; `scale-weekly.yml` also reads `SLACK_WEBHOOK_URL` for its notification.

`GITHUB_TOKEN` itself is **automatically provided** by GitHub Actions.

## Running Your App Manually

Published images are available from GHCR under the `latest` tag or a version tag:

```bash
# Pull the published images
docker pull ghcr.io/vigil-soc/vigil-backend:latest
docker pull ghcr.io/vigil-soc/vigil-daemon:latest

# Run with the compose file in the code repository
docker compose -f infra/docker/docker-compose.yml up -d
```

The compose setup is driven by `start.sh` in the code repository; `scripts/vigil-compose.sh` is the backup and restore tool for a Compose deployment.

## Future: Enabling Deployment

No workflow currently deploys Vigil, and there is no deployment job waiting to be switched on — `ci-cd.yml` has no `deploy-staging` job, commented or otherwise. Enabling deployment means writing a new job (and configuring the secrets and targets it needs).

For more detail, see:
- [CI/CD Guide](/docs/ci-cd/) - Full CI/CD documentation
- [Deployment Guide](/docs/deployment/) - Deployment guide
{% endraw %}
