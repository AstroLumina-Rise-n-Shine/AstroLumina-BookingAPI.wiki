# AstroLumina Booking API Wiki

A production-ready Express API that orchestrates Cal.com bookings, sends emails via Resend, stores persistent data in Cloudflare D1, and serves PDF attachments from Cloudflare R2 — with all secrets managed by Doppler. It is one of the three AstroLumina backends, next to the [Astrology API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AstrologyAPI/wiki) and the [Payment API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki), served to the [Frontend](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Frontend/wiki) and deployed as a single container from `ghcr.io/astrolumina-rise-n-shine/astrolumina-bookingapi`.

## Pages

| Page | Purpose |
|---|---|
| [Architecture](Architecture) | Service role, request flow, structure, endpoints |
| [Development](Development) | Local setup, scripts, environment variables |
| [Security](Security) | Runtime protections and the CI security-scan pipeline |
| [Deployment](Deployment) | Docker, GHCR images, CI/CD release and staging promotion |

## Related repositories

- [AstroLumina-Frontend wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Frontend/wiki) — consumer of the API
- [AstroLumina-AstrologyAPI wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AstrologyAPI/wiki) / [AstroLumina-PaymentAPI wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki) — sibling backends
- [AstroLumina-DockerCompose wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki) — Compose orchestration (Traefik, blue-green)
- [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) / [AstroLumina-Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) — cluster manifests consumed by the staging promotion flow
- [AstroLumina-Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki) — Prometheus ServiceMonitors scraping `GET /metrics`
