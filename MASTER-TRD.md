# Master Technical Requirements Document (TRD)

**System:** Micro-Drone Delivery Platform (MDDP)  
**Version:** 1.0 draft  
**Architecture status:** Proposed baseline; confirm against chosen aircraft SDK, connectivity, jurisdiction and deployment environment.

## 1. Technical principles

1. Use a manufacturer-supported aircraft and documented SDK/API. Flight stabilization and low-level safety remain on the aircraft's approved flight controller.
2. Treat the cloud platform as mission orchestration, monitoring, policy, custody and evidence—not as a replacement autopilot.
3. Safety gates are deterministic and fail closed. LLM/AI outputs are advisory and cannot authorize flight, open a cargo bay or override an interlock.
4. Keep every aircraft/vendor integration behind an adapter interface.
5. Preserve wide-field cameras, auxiliary/tactical-labelled civilian sensors, AI-assisted delivery-area identification and landing support, an attachable benign-cargo box, and consent-based one-to-one verification of the actual enrolled customer at a landed handover station (supported core capability; voluntary per customer, with OTP/QR alternative). No crowd scanning, watchlists, remote identification, persistent person tracking, human-targeting, harmful payload or in-flight cargo release.
6. Loss of network/cloud must not disable aircraft-native failsafes.
7. Maintain a strict boundary between simulation/test and production aircraft.

## 2. Proposed technology stack

| Layer | Proposed technology | Notes |
|---|---|---|
| Operator console | Next.js App Router, React, TypeScript, Tailwind, accessible component library | Mission, aircraft, orders, recipient and admin screens |
| Backend API | NestJS / TypeScript | Auth, RBAC, orders, missions, integrations, policy and audit |
| Database | PostgreSQL + Prisma | Transactional state, custody, orders, aircraft, missions and audit |
| Queue/cache | Redis + BullMQ | Notifications, event processing, scheduled jobs; not safety-critical flight control |
| Telemetry ingress | MQTT over TLS or vendor webhook/WebSocket adapter | Select only after aircraft/vendor decision; validate command and telemetry contracts |
| Realtime UI | WebSocket/SSE gateway | Operator view; stale status clearly indicated |
| Perception service | Python/FastAPI optional | Wide-field camera and auxiliary sensor observations; advisory delivery-area/landing-zone assessment; no person-targeting model |
| Recipient verification adapter | Backend integration / approved identity-verification provider | Customer enrollment, consent lifecycle, order-bound one-to-one face verification and provider liveness result at landed handover; OTP/QR alternative; no general identity search |
| Object storage | S3-compatible encrypted object store | Restricted images, documents, evidence and logs with lifecycle rules |
| Observability | OpenTelemetry, Prometheus-compatible metrics, centralized structured logs | Alerts for stale data, failed integrations and state inconsistencies |
| Deployment | Docker, managed PostgreSQL/Redis, IaC | Hosting region and cloud vendor TBD |
| Aircraft edge | Vendor-supported SDK/runtime | Exact platform/model/API TBD; do not custom-build flight controller in MVP |

The stack is a recommendation, not a video-observed fact. It may be adjusted after discovery while preserving contracts and safety properties.

## 3. Logical components

- Web Console: responsive control-room UI for aircraft, orders, missions, recipients, alerts, maintenance and audits.
- Identity Service: login, MFA, RBAC, session revocation and privileged-action checks.
- Order Service: delivery request, cargo declaration, eligibility, booking state and recipient token issuance.
- Aircraft Registry: aircraft identity, capability profile, vendor adapter, maintenance and inspection state.
- Mission Orchestrator: readiness checks, operator assignment, route/site reference, lifecycle and command correlation.
- Policy Engine: deterministic gates for cargo, operating site, geofence, weather, aircraft health, operator and recipient handover.
- Vendor Adapter: translates approved vendor telemetry/events/commands into canonical internal contracts.
- Telemetry Service: ingestion, schema validation, timestamp/source provenance, freshness and state projection.
- Perception Adapter: consumes permitted detections; emits advisory obstacle/landing-zone observations with confidence and age.
- Payload Custody Service: cargo identity, load confirmation, compartment state, recipient authorization and handover evidence.
- Notification Service: email/SMS/push integrations with retry and delivery status.
- Audit/Evidence Service: append-only business/security event record and protected evidence references.
- Maintenance Service: checklists, battery/aircraft service, defects and grounded status.

## 4. Data flow

```mermaid
flowchart LR
  Recipient[Recipient App / Handover Station] --> API[Backend API]
  Operator[Operator Web Console] --> API
  API --> Policy[Safety & Eligibility Policy]
  API --> Orders[Order / Cargo Service]
  API --> Missions[Mission Orchestrator]
  Missions <--> Adapter[Aircraft Vendor Adapter]
  Adapter <--> Aircraft[Vendor Flight Controller / Aircraft]
  Aircraft --> Telemetry[Telemetry Ingest]
  Telemetry --> Events[Event Bus / Queue]
  Events --> DB[(PostgreSQL)]
  Events --> UI[Realtime Gateway]
  Sensors[Permitted Sensor Stream] --> Perception[Advisory Perception Service]
  Perception --> Events
  Orders --> Custody[Payload Custody]
  Custody --> Policy
  API --> Audit[Audit / Evidence]
  Missions --> Audit
```

## 5. Canonical aircraft adapter contract

Each vendor adapter shall expose normalized operations and events. Exact vendor calls remain implementation-specific.

- `getAircraftStatus(aircraftId)` — return identity, armed/flight state, health, battery and source timestamp.
- `getCapabilities(aircraftId)` — return vendor-declared payload/mission/safety capabilities and version.
- `submitApprovedMission(aircraftId, missionRef, approvedPlanRef)` — only after backend policy and operator approval; return vendor command reference.
- `requestSafeAction(aircraftId, action, reason, actor)` — only supported safe actions; require acknowledgement and audit.
- `getMissionStatus(vendorMissionRef)` — authoritative status projection.
- `subscribeTelemetry(aircraftId)` — normalized telemetry events.

Adapter must never expose arbitrary raw command passthrough to the browser. Unsupported operations return typed errors. Idempotency keys and correlation IDs are mandatory for commands.

## 6. Core technical gates

- Aircraft model and SDK selected, supported and within manufacturer operating envelope.
- Vendor API access, rate limits, cloud/on-prem requirements and command semantics documented.
- Telemetry freshness thresholds selected per field and source.
- Geofence/map/airspace and weather providers approved.
- Mission and handover state transitions validated transactionally.
- Compartment interlock supports fail-closed state and safe-state evidence.
- No cloud-only dependency for flight-controller failsafe behavior.
- Simulation adapter cannot reach production aircraft; production adapter rejects simulation credentials.

## 7. API design

REST JSON under `/api/v1`; OpenAPI required. WebSocket event channel under `/ws/v1`. Internal event envelope includes `eventId`, `eventType`, `occurredAt`, `receivedAt`, `source`, `correlationId`, `schemaVersion` and payload. Use UTC ISO 8601 timestamps. Financial or flight state must not be inferred from client-supplied values.

## 8. Data architecture

PostgreSQL is system of record for users, roles, sites, geofences, aircraft, capabilities, inspection, cargo, orders, recipient tokens, missions, approvals, command audit, payload custody, handover, incidents and maintenance. Telemetry may be partitioned by time or moved to a time-series store after volume is measured. Raw media/evidence goes to encrypted object storage with retention policies. Redis is ephemeral queue/cache only; no sole copy of mission or custody state.

## 9. Security architecture

- TLS for every external/internal service connection; mutual TLS for supported device/adapter links.
- Secrets stored in managed secret storage; never commit `.env`, keys, tokens or certificates.
- MFA and role checks for every privileged action.
- Explicit allowlist of aircraft and command types.
- Replay protection, token expiry, nonce/idempotency and command acknowledgement.
- Signed/verified firmware updates only through vendor-supported process.
- Audit logs append-only to application roles; access and exports logged.
- Untrusted sensor labels, media metadata and imported text never become executable instructions.

## 10. Safety and fail-safe behavior

The aircraft's certified/vendor-provided failsafe remains authoritative for lost link, low battery or hardware fault. Backend policy blocks dispatch on stale/unknown data. If mission status is ambiguous, system must not send a contradictory command; it must surface `STATE_UNKNOWN`, preserve evidence and require operator/vendor reconciliation. Cargo remains locked unless landed-safe conditions and recipient/authorization checks are all satisfied.

## 11. Deployment topology

Separate `local`, `staging/simulation` and `production` environments, with distinct credentials and aircraft allowlists. Production flight commands require explicit environment enablement, approved aircraft IDs and a signed release gate. Database backups, object-store versioning, restore tests, key rotation, vulnerability scanning and incident runbooks are required before pilot.

## 12. Technical acceptance

- OpenAPI contract passes lint and integration tests.
- Vendor simulator adapter passes command/telemetry contract tests.
- Duplicate/out-of-order telemetry cannot regress final mission state.
- Network disconnection scenarios preserve safe aircraft behavior and correct UI uncertainty.
- Cargo unlock API rejects all invalid state combinations.
- Customer face-verification adapter passes enrollment, customer account/identity binding, explicit consent, one-to-one match, provider liveness, signed/replay-protected callback, consent withdrawal, deletion and OTP/QR alternative tests.
- RBAC, MFA, replay and audit tests pass.
- No crowd-biometric search, human-targeting endpoint/model or aerial cargo-drop command is present.


Detailed customer face enrollment, verification, API, privacy and acceptance requirements: see `RECIPIENT-FACE-VERIFICATION-SPEC.md`.
