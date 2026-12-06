# Bootstrap Guide

## Suggested application repositories

- `micro-drone-delivery-backend`: API, policy, orders, missions, vendor adapters, telemetry, custody and workers.
- `micro-drone-delivery-frontend`: operator console and recipient handover interface.
- Optional `micro-drone-delivery-infrastructure`: IaC, deployment manifests and environment policies.

## Initial backend setup

Recommended baseline: Node.js LTS, NestJS, TypeScript, Prisma, PostgreSQL, Redis/BullMQ, OpenAPI, Docker and automated tests. Python/FastAPI perception service is optional and must remain advisory-only.

## Initial frontend setup

Next.js App Router, React, TypeScript, accessible UI components, typed API client and WebSocket/SSE client. Do not place safety policy or mission command logic in the browser.

## Environment variables (names only)

`DATABASE_URL`, `REDIS_URL`, `AUTH_ISSUER`, `AUTH_CLIENT_ID`, `AUTH_CLIENT_SECRET`, `SECRET_MANAGER_REF`, `OBJECT_STORE_BUCKET`, `OBJECT_STORE_ENDPOINT`, `MAP_PROVIDER_KEY_REF`, `WEATHER_PROVIDER_KEY_REF`, `NOTIFICATION_PROVIDER_KEY_REF`, `AIRCRAFT_VENDOR_BASE_URL`, `AIRCRAFT_VENDOR_CREDENTIAL_REF`, `AIRCRAFT_ENVIRONMENT`, `ALLOWED_AIRCRAFT_IDS`, `SIMULATION_MODE`, `LIVE_FLIGHT_ENABLED`.

Secrets are references to a secret manager, not literal values. Do not add real credentials to Git or chat.

## First-run checks

- Database migrations apply cleanly.
- Seed only synthetic users/sites/aircraft.
- Simulator is the default aircraft provider.
- Production adapter cannot be selected in local/staging.
- Live-flight flag defaults to `false` and requires release approval.
- API OpenAPI document is generated and linted.
