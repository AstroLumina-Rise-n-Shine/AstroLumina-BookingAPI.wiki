# Deployment

## Docker

```bash
# Build and start the service (repo docker-compose.yml, single service)
docker compose up -d
docker compose logs -f booking-api
docker compose down

# Manual build and run
docker build -t astrolumina-booking-api:latest .
docker run -p <PORT>:<PORT> --env-file .env astrolumina-booking-api:latest
```

Full-stack orchestration (Traefik, blue-green, three environments) lives in the [DockerCompose wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki).

## Images

Automatically built and pushed to GitHub Container Registry:

```
ghcr.io/astrolumina-rise-n-shine/astrolumina-bookingapi:latest
ghcr.io/astrolumina-rise-n-shine/astrolumina-bookingapi:v1.0.0
```

The pipeline derives the next tag from `VERSION.json` — currently `major: 2`, `minor: 0` — with a `vX.<minor>.<patch>` semver pattern (`{{version}}`, `{{major}}.{{minor}}`, `{{major}}`).

## CI/CD pipeline

Triggered by a **PR merged to `main`** (or a manual `workflow_dispatch`):

1. **Auto-version** — reads `VERSION.json` for major/minor, increments the patch from the latest tag, creates and pushes a git tag. Manual dispatch always forces a new version; docs/infra-only merges reuse the latest tag and cut no new image.
2. **Docker build** — builds from the new tag and pushes to GHCR.

```mermaid
flowchart LR
    PR["PR merged to main"] --> CD["change detection<br/>(app code only)"]
    CD -->|"code changed"| TAG["git tag"]
    CD -->|"docs/infra only"| SKIP["reuse latest tag, no image"]
    TAG --> IMG["Build & push image<br/>ghcr.io/...astrolumina-bookingapi"]
    IMG --> PROMO["Promote Staging workflow<br/>(after build succeeds)"]
    PROMO -->|"staging idle-color bump + live flip"| PRS["PRs to Kubernetes / Helm / DockerCompose repos"]
    PRS -->|"human merges"| APPLY["Apply on the staging host"]
```

The `Promote Staging` workflow runs only after a successful `Build and Deploy` of a real merge into `main`. It resolves the version from the git tag on the merge commit, then opens one PR per orchestration repo (`AstroLumina-Kubernetes`, `AstroLumina-Helm`, `AstroLumina-DockerCompose`) that bumps the idle-color image (`30-booking-api-deployment.yaml`) and flips the routing selector for staging. Merge stays manual: a human merges each promotion PR (see the [DockerCompose Blue-Green](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki/Blue-Green) page for the traffic-switch model).

## Render option

```text
Build Command:  npm run render-build
Start Command:  npm start
Node Version:    22.x
```
