# Architecture

The BookingAPI is a **single-service deployment** that orchestrates multiple external services: Cal.com for scheduling, Resend for templated email, Cloudflare D1 (SQLite) for persistent bookings data, and Cloudflare R2 for PDF attachments.

## Request flow

```mermaid
flowchart TD
    FE["Frontend (React)"] -->|"GET/POST /api/*"| ORCH["BookingAPI (1 replica)"]
    subgraph APIBOX["BookingAPI orchestration"]
        MW["Security middleware<br/>(Helmet, CORS, rate limit)"] --> VAL["Routes (Zod validation)"]
        VAL --> DL["Data layer<br/>(D1 SQLite, R2 PDFs)"]
    end
    VAL --> SC["Cal.com API<br/>(scheduling, Zoom links)"]
    VAL --> EM["Resend<br/>(templated emails)"]
    VAL --> ST["Cloudflare R2<br/>(PDF storage)"]
    EM --> FE2["Email to client"]
```

- Healthcheck: `GET /health` every 30s.
- Container resources: 0.125–1 CPU, 128M–1G RAM.
- Monitoring: Sentry error tracking + CPU profiling; Prometheus metrics on `GET /metrics` (scraped in-cluster by the ServiceMonitors in the [Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki); not exposed through Traefik).
- Secrets: 100% of credentials flow through Doppler (see [Security](Security)).

## Project structure

```text
src/
├── server.ts            # Express entry point + graceful shutdown
├── instrument.ts        # Sentry initialization (imported first)
├── config/
│   ├── env.ts           # Zod-based environment validation
│   └── session-slugs.ts # Session key → Cal.com slug mapping
├── middleware/
│   ├── security.ts      # Helmet, CORS, rate limiter
│   └── error-handler.ts # Custom error types + global handler (Axios/Cal.com aware)
├── routes/
│   ├── health.ts        # GET /health
│   ├── event-types.ts   # Event types + sessions listing
│   ├── bookings.ts      # Booking CRUD + reschedule + cancel
│   ├── availability.ts  # Available slots lookup
│   ├── email.ts         # Email sending with R2 attachments
│   └── events.ts        # Webhook handler for Cal.com events
├── services/
│   ├── calcom.ts        # Cal.com API client (axios)
│   └── d1.ts            # Cloudflare D1 client
├── db/migrate.ts        # D1 database migrations
└── types/calcom.ts      # Cal.com TypeScript interfaces
```

## Cal.com API versions

| Resource | API Version |
|---|---|
| Event Types | `2024-06-14` |
| Availability / Slots | `2024-09-04` |
| Bookings | `2026-02-25` |

## Sessions

| Session key | Title | Duration | Price |
|---|---|---|---|
| `astrograma-natala-si-karmica` | Astrograma Natală și Karmică | 120 min | €75 |
| `astrograma-relationala` | Astrograma Relațională | 90 min | €75 |
| `astrograma-previzionala` | Astrograma Previzională | 90 min | €75 |

Each session collects: phone number, birth date, birth place, and birth time.

## Endpoints

| Group | Call | Purpose |
|---|---|---|
| Health/metrics | `GET /health` · `GET /metrics` | Status and Prometheus exposition |
| Sessions | `GET /api/sessions` | The 3 session types with Cal.com event type status (primary listing endpoint) |
| Event types | `GET /api/event-types`, `GET /api/event-types/:id` | Cal.com event types on the account |
| Availability | `GET /api/availability/slots` (`eventTypeId`, `startTime`, `endTime` required; `timeZone` defaults to `Europe/Bucharest`), `GET /api/availability/slots/session/:sessionKey` | Available booking slots |
| Bookings | `GET /api/bookings` (filters: `status`, `attendeeEmail`, `eventTypeId`, `afterStart`, `beforeEnd`, `take`, `skip`), `GET /api/bookings/:uid`, `POST /api/bookings`, `PATCH /api/bookings/:uid/reschedule`, `DELETE /api/bookings/:uid` | Booking lifecycle; `POST` accepts `sessionKey` (recommended) or `eventTypeId`, auto-adds the Zoom link as meeting location, and collects birth chart data via `bookingFieldsResponses` |
| Email | `POST /api/send-email` (templates: `ghid-saturn`, `soarele-stralucirea-ta`), `POST /api/send-email-with-attachments` | Templated mail; the attachments variant downloads PDFs from R2 (`R2_BASE_URL/pdfs/`), attaches them, and deletes the temp files after sending |

Error responses: `400` invalid input, `404` route not found, `413` payload > 1 MB, `429` rate limit, `500` internal, `502` bad gateway (Cal.com upstream error). See [Security](Security) for stack-trace behavior and secrets handling.
