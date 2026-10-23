# Development

## Prerequisites

- Node.js 24 (pinned in `.nvmrc`; the Dockerfile uses `node:24-alpine`) with TypeScript 5.8 (strict mode, ESM).
- An npm-lockfile-driven install (`npm ci`).
- Cal.com, Resend, Cloudflare D1/R2 credentials — all normally sourced from Doppler, never committed: `.env` is gitignored, `.env.example` is the template.

## Commands

```bash
# Install dependencies
npm install

# Development (auto-reload with tsx)
npm run dev

# Type checking
npm run typecheck

# Production build and run
npm run build
npm start

# D1 database migrations
npm run d1:migrate
```

The server runs on `http://localhost:<PORT>` (configurable via `BOOKING_API_SERVER_PORT`). `npm run render-build` performs the clean install + build used by the Render option in [Deployment](Deployment).

## Environment variables

Copy `.env.example` to `.env`; the Zod-validated config fails fast at startup when a required variable is missing.

| Variable | Required | Description |
|---|---|---|
| `NODE_ENV` | Yes | `development`, `staging` or `production` |
| `BOOKING_API_SERVER_PORT` | Yes | Server port (local process and inside the container) |
| `BOOKING_API_SENTRY_DSN` | Yes | Sentry DSN for error tracking |
| `RESEND_API_KEY` | Yes | Resend API key for sending emails |
| `CALCOM_API_KEY` | Yes | Cal.com API key with bookings/write permissions |
| `CALCOM_BASE_URL` | Yes | Cal.com API base URL |
| `R2_BASE_URL` | Yes | Cloudflare R2 base URL (without `/pdfs` — appended automatically) |
| `D1_ACCOUNT_ID` / `D1_DATABASE_ID` / `D1_API_TOKEN` | Yes | Cloudflare D1 credentials |
| `CORS_ORIGINS` | No | Comma-separated origins; when omitted the whitelist is built from the `*_SERVER_*` endpoint pairs below plus the Cloudflare Pages domains |
| `ASTROLOGY_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Astrology API endpoints (for CORS) |
| `BOOKING_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Booking API endpoints |
| `PAYMENT_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Payment API endpoints (for CORS) |
| `FRONTEND_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Frontend endpoints (for CORS) |

### Default CORS origins

Without `CORS_ORIGINS`, the API allows requests from all four services (Frontend, Astrology API, Booking API, Payment API) over HTTP and HTTPS on `localhost`, `192.168.122.10-12` and each service DNS (both the Docker Compose and Kubernetes endpoint pairs), plus:

- `https://astrolumina.pages.dev`
- `https://develop.astrolumina.pages.dev`
- `https://astrolumina.com`
- `https://astrolumina.ro`

## Tests

Suites live in `test/` (CORS behavior, HTML escaping, session-slug mapping, shared setup in `test/setup-env.ts`), run with `npm test` (`node:test` via tsx).
