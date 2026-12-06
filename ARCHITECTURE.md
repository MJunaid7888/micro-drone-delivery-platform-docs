# System Architecture

## Architecture overview

MDDP uses a web/API control plane plus a vendor-approved aircraft/edge plane. The control plane coordinates delivery orders, dispatch policy, operator approvals, events, cargo custody and reporting. The aircraft's manufacturer-supported flight controller executes the permitted flight plan and provides its own safety mechanisms.

```mermaid
flowchart TB
  subgraph Users
    Owner[Platform Owner]
    Dispatcher[Dispatcher]
    Pilot[Remote Pilot / Operator]
    Recipient[Recipient]
    Maint[Maintenance Technician]
  end
  subgraph Cloud[Application Control Plane]
    Web[Next.js Operations Console]
    API[NestJS API]
    Auth[Identity + RBAC + MFA]
    Policy[Deterministic Policy Engine]
    Mission[Mission Orchestrator]
    Order[Order + Cargo Service]
    Custody[Payload Custody / Handover]
    Adapter[Vendor Adapter]
    Telemetry[Telemetry Ingest + Realtime]
    Audit[Audit / Evidence]
    Notify[Notification Service]
    DB[(PostgreSQL)]
    Queue[(Redis / Queue)]
    Store[(Encrypted Object Storage)]
  end
  subgraph Site[Controlled Delivery Site]
    Station[Recipient Handover Station]
    Drone[Approved Micro-UAS + Vendor Flight Controller]
    Sensors[Wide-field camera / auxiliary situational sensors]
  end
  Owner --> Web
  Dispatcher --> Web
  Pilot --> Web
  Maint --> Web
  Recipient --> Station
  Station --> API
  Web --> API
  API --> Auth
  API --> Policy
  API --> Order
  API --> Mission
  Order --> Custody
  Mission --> Adapter
  Adapter <--> Drone
  Drone --> Telemetry
  Sensors --> Drone
  Telemetry --> Queue
  Queue --> DB
  API --> DB
  API --> Audit
  API --> Notify
  Audit --> Store
```

## Trust boundaries

1. User browser ↔ public API: authenticated, rate-limited, CSRF/XSS controls.
2. API ↔ internal services: service identity, least privilege, TLS.
3. Cloud ↔ vendor/aircraft: vendor-specific authentication, narrow command allowlist, replay protection and command acknowledgement.
4. Aircraft ↔ physical environment: flight safety belongs to aircraft, operator and approved procedures; cloud is not a safety-critical control loop.
5. Recipient ↔ customer app/ground handover station ↔ identity-verification provider: customer-bound enrollment, explicit consent, order/site-bound 1:1 face verification, provider liveness and short-lived result; OTP/QR alternative and rate limits.
6. Media/evidence ↔ application: malware scanning, signed metadata, privacy controls and retention.

## Architectural decisions

- ADR-001: Vendor-supported aircraft integration rather than custom flight stack in the MVP.
- ADR-002: No mid-air cargo release; landing and safe-state interlock required for access.
- ADR-003: Customer face verification is a supported delivery capability, with voluntary explicit-consent enrollment and one-to-one verification of the customer bound to the order at the stationary landed handover station. OTP/QR remains an equivalent alternative. No crowd search or remote person identification.
- ADR-004: Deterministic policy engine for dispatch/hand-over gates; AI detections are advisory.
- ADR-005: PostgreSQL as transactional system of record; Redis is not authoritative state.
- ADR-006: Simulation and production credentials/aircraft allowlists are isolated.

## Scalability path

Start with one tenant, one aircraft model and one operating site. Add aircraft through the adapter contract, additional sites through site/geofence configuration, and fleet scheduling only after single-aircraft safety evidence is complete. Do not scale flight volume before operational reliability, maintenance and incident response have been proven.
