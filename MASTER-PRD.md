# Master Product Requirements Document (PRD)

**Product:** Micro-Drone Delivery Platform (MDDP)  
**Version:** 1.0 draft  
**Status:** Requirements baseline pending client discovery, aircraft selection and jurisdiction review  
**Repository:** Documentation-only

## 1. Executive summary

MDDP is a supervised civilian delivery platform built around a small commercial quadcopter/micro-UAS. It converts the broad concepts visible in the reference video—small aircraft, cameras, auxiliary sensors and a modular payload—into a lawful cargo-delivery workflow. The system shall accept eligible delivery requests, validate cargo and operational conditions, assign an approved aircraft, prepare a mission within a configured geofence, monitor telemetry, support safe landing, authenticate the actual customer bound to the delivery using consent-based one-to-one face verification when enrolled, with OTP/QR as an equivalent alternative, at the landed handover station, unlock a cargo compartment only after landing, record proof of handover and handle exceptions.

The video is a threat-awareness presentation rather than a functioning product demo. It does not provide aircraft specifications or software behavior. Accordingly, this PRD defines product behavior and leaves physical performance parameters for the selected aircraft and aviation approvals.

## 2. Product objectives

- O-01: Enable a controlled-site pilot for delivery of approved small, non-hazardous cargo.
- O-02: Keep a human operator in control of mission authorization, supervision and exception decisions.
- O-03: Ensure every delivery is traceable from booking to proof of handover or return.
- O-04: Prevent dispatch when aircraft health, weather, site, geofence, cargo or approval gates fail.
- O-05: Minimize collection and retention of personal/camera data.
- O-06: Integrate through documented aircraft-vendor interfaces rather than inventing an unvalidated flight stack.

## 3. Users and roles

| Role | Responsibilities |
|---|---|
| Platform Owner | Configure tenant, sites, policies, integrations, access and retention |
| Operations Dispatcher | Create/validate orders, assign aircraft and coordinate recipients |
| Remote Pilot / Flight Operator | Inspect readiness, authorize take-off, supervise and abort/return/land |
| Safety Officer | Approve operational envelopes, review hazards, incidents and flight records |
| Maintenance Technician | Inspect aircraft, batteries, sensors and service records |
| Recipient | Receive delivery notice, authenticate at the handover point and retrieve cargo |
| Auditor / Read-only Reviewer | Review mission, approval, delivery, maintenance and incident records |

Role separation is mandatory for privileged actions. A single individual may hold multiple roles in a small pilot only if the client accepts the compensating controls and audit trail.

## 4. Primary user journeys

### 4.1 Create and accept a delivery
1. Dispatcher enters pickup/drop-off site, recipient contact, cargo category, declared mass/size and delivery window.
2. System validates the item against the allowlist/prohibited list and configured aircraft payload envelope.
3. System checks route/site eligibility, geofence, airspace status, weather source freshness, operating hours and available aircraft.
4. If any gate is failed, stale or unknown, order is blocked or marked for manual review.
5. Eligible order becomes `READY_FOR_DISPATCH`; dispatcher assigns an aircraft and operator.

### 4.2 Preflight and launch
1. Operator reviews aircraft identity, inspection checklist, battery/health, payload confirmation, route preview and risk summary.
2. System verifies valid operator session, approvals, aircraft state, geofence and all required data freshness.
3. Operator explicitly authorizes the mission.
4. Flight controller/vendor system remains the authoritative flight-control layer. MDDP sends only documented, permitted mission commands and monitors acknowledgements.
5. Any failure or inconsistent status prevents launch and creates an audit event.

### 4.3 Supervise flight
1. Dashboard presents aircraft position/quality, mission progress, battery/health, link quality and warnings.
2. Operator can request the supported safe action (hold, return-to-home or land) according to aircraft capabilities and site procedures.
3. Cloud outage does not override aircraft-native failsafes. Commands are acknowledged, correlated and audited.
4. If telemetry becomes stale or a safety threshold is breached, the mission is escalated to an exception state and operator is alerted.

### 4.4 Landed recipient handover
1. Aircraft reaches the approved landing zone and reports a verified landed/safe state.
2. Cargo bay remains locked until landed-safe/safe-motor state, a valid single-use recipient verification grant (face 1:1 with liveness or QR/OTP), correct order/site binding and applicable operator authorization are all confirmed.
3. The customer chooses consented one-to-one face verification against the previously enrolled customer reference, or the equivalent single-use QR/OTP alternative. Face verification is a supported core capability, but participation is voluntary for each customer. The check runs through the authenticated customer app or stationary ground handover terminal—not the airborne camera feed.
4. Face verification must return a valid one-to-one match and required liveness result, or the chosen QR/OTP method must pass. The backend then re-checks landed-safe interlocks, order/site binding, cargo custody and operator policy before issuing a short-lived handover grant; a biometric match alone never unlocks the compartment.
5. The actual enrolled customer retrieves cargo and confirms receipt. The system records event time, mission, verification method, minimal provider result reference, consent reference where applicable, compartment state and delivery proof. Raw face images and biometric templates are not retained in the application by default; provider references and consent are governed by deletion and retention policy.
6. If recipient is unavailable or verification fails, cargo stays locked; mission follows return/secure-storage exception process.

### 4.5 Abort, return or emergency
1. Operator or aircraft failsafe transitions the mission to a documented safe state.
2. Cargo remains secured.
3. System alerts operations and preserves telemetry and event timeline.
4. Incident workflow records the reason, action, location, evidence and follow-up owner.

## 5. Functional requirements

Priority: **MUST** = required for first controlled pilot; **SHOULD** = strongly recommended; **LATER** = future release after safety review.

### 5.1 Identity, roles and audit
- FR-001 MUST support authenticated users and role-based permissions.
- FR-002 MUST require MFA for owner, dispatcher, operator and maintenance privileged accounts.
- FR-003 MUST record immutable audit events for sign-in, configuration, order, approval, mission command, payload access and incident actions.
- FR-004 MUST apply least privilege and session expiry; secrets must not be exposed to browser clients.

### 5.2 Aircraft and readiness
- FR-010 MUST register aircraft model, serial/asset identifier, vendor integration, firmware/software version and permitted operating profile.
- FR-011 MUST ingest supported aircraft state, battery/health, location and link telemetry with source timestamp and freshness.
- FR-012 MUST prevent assignment when aircraft is grounded, in maintenance, health-failed, unverified or outside policy.
- FR-013 MUST support preflight inspection checklist and maintenance status.
- FR-014 SHOULD support multiple aircraft while keeping one-aircraft pilot simple.

### 5.3 Delivery order and cargo
- FR-020 MUST create, edit, cancel and track a delivery request with pickup/drop-off sites and delivery window.
- FR-021 MUST collect cargo declaration, category, dimensions and mass where available.
- FR-022 MUST enforce an explicit approved-item allowlist and prohibited-item policy.
- FR-023 MUST reject unknown, undeclared or prohibited cargo; no dispatcher override may bypass legally prohibited items.
- FR-024 MUST compare declared payload against aircraft/vendor-approved envelope; missing data blocks dispatch.
- FR-025 MUST associate each cargo item with a tamper-evident custody record.

### 5.4 Mission planning and operation
- FR-030 MUST use configured geofences, approved landing sites and operating windows.
- FR-031 MUST show route and site preview to the operator before launch.
- FR-032 MUST block launch when airspace/site permission is unknown or denied, weather data is stale/out of bounds, aircraft health is inadequate or operator is not assigned.
- FR-033 MUST require an explicit operator launch authorization.
- FR-034 MUST use aircraft-supported mission and safety interfaces; the platform must not directly replace the flight controller.
- FR-035 MUST record command request, actor, acknowledgement, result and timestamp.
- FR-036 MUST support documented return/land/abort flows within aircraft capabilities.
- FR-037 MUST not permit mid-air payload release.
- FR-038 MUST associate each mission with a pre-approved delivery/landing area; the perception service may assess that area and flag obstructions, while the vendor flight controller and authorized operator retain landing authority.

### 5.5 Perception and sensor awareness
- FR-040 MUST display supported camera/sensor status and timestamps.
- FR-041 MUST support wide-field visual observation and vendor-supported situational-awareness sensors for navigation context, obstacle awareness and delivery-site/landing-zone assessment.
- FR-042 MUST support AI-assisted identification of the pre-approved delivery area/landing zone and provide an advisory assessment of visible surface/obstruction conditions; 'target area' means the designated delivery/landing area only, never a person or other living target.
- FR-043 MUST provide one-to-one face verification for an enrolled customer as a supported recipient-authentication capability. Each customer must explicitly opt in; verification is bound to the customer and delivery and may occur only at a stationary handover station after verified landed-safe state. OTP/QR remains an equivalent alternative.
- FR-044 MUST NOT perform crowd scanning, watchlist matching, remote identification of passers-by, persistent person tracking, emotion inference or human-targeting.
- FR-045 MUST clearly label AI detections as advisory and display confidence/uncertainty; AI alone may not authorize take-off, landing, cargo access or any safety-critical action.
- FR-046 MUST fall back to operator/manual procedure and OTP/QR when perception or face verification is unavailable, uncertain, declined or fails.

### 5.6 Recipient and handover
- FR-050 MUST support consent-based one-to-one face verification of the actual enrolled customer for an order, plus single-use QR/OTP as an equivalent alternative for customers who decline, cannot complete or fail biometric verification.
- FR-051 MUST bind each verification attempt to the order, actual enrolled customer, active consent, challenge, validity window and handover point. The product must not perform 1:N identification, gallery/crowd search or watchlist matching. Legal-identity claims require a separate approved identity-proofing step.
- FR-052 MUST require verified landed/safe aircraft state before compartment unlock.
- FR-053 MUST record compartment lock/open/closed state where supported by hardware.
- FR-054 MUST keep cargo locked on invalid token, uncertain aircraft state, tamper alert or connectivity/authentication failure.
- FR-055 MUST create proof-of-delivery or a failed-handover record.

### 5.7 Notifications and reporting
- FR-060 MUST notify authorized users of dispatch, arrival, delay, abort, return, handover and incident events.
- FR-061 MUST provide current mission view, historical mission timeline and delivery status.
- FR-062 SHOULD provide operational reports for completion rate, exception categories, aircraft utilization and maintenance.
- FR-063 MUST retain original timestamps and source identifiers for telemetry and evidence.

### 5.8 Administration and integrations
- FR-070 MUST support configuration of aircraft vendor adapter, maps, weather, notification and identity providers.
- FR-071 MUST health-check integrations and surface disconnected/stale providers.
- FR-072 MUST maintain separate sandbox/simulation and production credentials.
- FR-073 MUST prevent test-mode commands from reaching production aircraft and vice versa.

## 6. Non-functional requirements

- NFR-001 Safety: software shall fail closed on unknown/invalid readiness, cargo, identity or interlock state.
- NFR-002 Availability: proposed cloud-service objective 99.5% monthly during pilot operating windows; confirm with client. This does not imply flight safety depends on cloud uptime.
- NFR-003 Telemetry: target UI update latency <= 2 seconds for connected telemetry after provider receipt; validate against aircraft/vendor interface.
- NFR-004 Command integrity: every control request must be authenticated, authorized, idempotency-protected where applicable and acknowledged by the aircraft adapter.
- NFR-005 Security: TLS in transit, encryption at rest, managed secrets, MFA and tamper-evident audit events.
- NFR-006 Privacy: data minimization, privacy zones, purpose limitation, explicit and revocable biometric consent, equivalent non-biometric access, restricted access and configurable retention. Face verification is one-to-one and handover-only; raw images/templates are not retained by the application by default.
- NFR-007 Reliability: duplicate or delayed events must not duplicate delivery, unlock or mission transitions.
- NFR-008 Observability: structured logs, metrics, traces, integration health and operator-visible fault state.
- NFR-009 Accessibility: responsive operator console with readable alerts, keyboard navigation and clear status semantics.
- NFR-010 Maintainability: adapters isolate aircraft vendor, maps, weather, notification and identity providers.
- NFR-011 Portability: containerized backend and infrastructure-as-code where practical.
- NFR-012 Data integrity: every important state transition records actor/system, source, timestamp and correlation ID.

## 7. First release scope

MVP includes one selected aircraft, one controlled delivery site, one approved cargo profile, a web operations console, order/recipient management, vendor telemetry integration, mission checklist/approval, landed handover and incident logging. Real flights are disabled until M08 release gates pass. The MVP does not promise autonomous free-flight, BVLOS, swarm operation or a specific range/time/cargo mass before hardware selection.

## 8. Acceptance outcomes

- A dispatcher cannot create a dispatchable order using unknown/prohibited cargo.
- An aircraft with stale telemetry, maintenance hold or failed health cannot be assigned/launched.
- Launch cannot occur without a qualified assigned operator and explicit approval.
- A route outside the approved geofence or with unknown site/airspace status is blocked.
- Loss of cloud connectivity does not defeat aircraft-native failsafe behavior.
- Payload compartment cannot unlock in flight or when landed/safe status is unknown.
- Invalid/expired/replayed recipient tokens and face-verification grants cannot open the compartment. Face-verification grants are order-, recipient-, site- and time-bound, single-use and require independent landed-safe/interlock checks.
- Successful handover and failed handover both produce an auditable record.
- Customer face verification is a supported core capability, but per-customer participation is voluntary and consented, one-to-one and restricted to the landed handover station; OTP/QR alternative is always available. No crowd scanning, watchlists, remote identity search or human-targeting exists. Mid-air cargo release is absent.

## 9. Release gates

M01 confirms use case, jurisdiction and aircraft. M02 passes simulation/vendor integration. M03 validates perception in a controlled environment. M04 passes compartment and fail-closed tests. M05 passes geofence/mission tests. M06 passes end-to-end order and handover tests. M07 passes operational alerting and evidence. M08 passes independent safety/security/flight validation. M09 allows only a controlled pilot under written permissions and operating procedures.
