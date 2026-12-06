# Product Scope, Assumptions and Decisions

## Product goal

Provide a supervised, auditable workflow for short-range delivery of approved small civilian cargo using a manufacturer-supported micro-UAS. The platform handles booking, eligibility, aircraft readiness, route/site checks, mission supervision, landed recipient handover, evidence and operational reporting.

## In scope

- One approved aircraft model for the initial pilot; multi-aircraft/fleet support is architected but staged.
- Designated take-off/landing sites and geofenced routes.
- Operator-supervised missions; VLOS-first operating model unless local permissions and safety case explicitly allow otherwise.
- Wide-field camera visual observation and auxiliary/tactical-labelled civilian sensors for situational awareness, obstacle cues and landing-zone assessment.
- AI-assisted identification of the pre-approved delivery area and advisory landing assessment.
- Customer face verification as a supported core capability: explicit opt-in enrollment and one-to-one verification of the actual customer bound to the order at a stationary landed handover point; OTP/QR remains an equivalent alternative.
- A secure, manufacturer-compatible cargo compartment for benign documents, approved medicines or small parcels.
- Booking, dispatch, payload eligibility, recipient OTP/QR, delivery proof, exception/return workflow.
- Telemetry, battery/aircraft health, alerts, maintenance and immutable audit events.
- Simulation and controlled test-site modes.

## Out of scope

- Weapons, explosives, incendiaries, harmful chemicals, payloads intended to injure, incapacitate or damage.
- Mid-air drop, airdrop, remote release over a person, vehicle, road or crowd.
- Crowd scanning, watchlist matching, unknown-person identification, persistent person tracking, emotion inference or human-targeting. One-to-one consented recipient verification at handover is allowed only within the privacy controls in `PRIVACY-DATA-GOVERNANCE.md`.
- Covert surveillance, stalking, eavesdropping or persistent tracking of individuals.
- Autonomous flight outside a defined and approved operational envelope.
- Swarm operations in the first release.
- Custom flight-controller firmware or bypassing manufacturer safety mechanisms in the first release.
- BVLOS, night, urban public-space or over-people operations unless separately approved and validated.

## Working assumptions (must be confirmed)

| ID | Assumption | Why it matters | Confirmation owner |
|---|---|---|---|
| A-01 | First release uses one commercial aircraft with vendor-supported telemetry/mission API | Avoids unvalidated custom flight stack | Client + engineering |
| A-02 | First pilot occurs on a controlled private site | Simplifies safe proving and site control | Client + operations |
| A-03 | Initial operating mode is VLOS with a trained remote pilot/operator | Conservative operating baseline | Client + aviation adviser |
| A-04 | Cargo is low-value, non-hazardous and within aircraft-manufacturer limits | Payload safety and eligibility | Client + aircraft vendor |
| A-05 | Delivery completes at a designated landing pad; cargo is not released in flight | Prevents unsafe drop behavior | Product owner |
| A-06 | Recipient verification supports consented one-to-one face verification of the enrolled customer plus OTP/QR alternative at landed handover | Identity-proofing scope, biometric provider, legal basis, consent, retention and deletion flow require approval before production; participation remains voluntary | Product owner / privacy lead |
| A-07 | Cloud application may be disconnected from aircraft during a link loss; aircraft's native failsafe remains authoritative | Flight safety cannot rely solely on cloud | Flight systems lead |
| A-08 | The first release is one client/tenant; multi-tenant SaaS is not required | Reduces data-isolation complexity | Client |

## Open decisions

- Operating country, regulator and local UAS category.
- Delivery site and route geometry.
- Aircraft manufacturer/model, payload support, SDK/API and warranty constraints.
- Maximum cargo mass/volume and prohibited-item list.
- Charging/battery logistics and maintenance responsibility.
- Human roles, remote pilot qualifications and operating hours.
- Connectivity and offline contingency.
- Maps, weather, identity, SMS/email and hosting vendors.
- Data residency, camera retention, support access and incident retention.
- Commercial service levels, delivery success definition and customer support workflow.

## Decision policy

An unresolved regulatory, aircraft-safety, cargo-eligibility or operator-training decision is a blocker for real flights. The software may continue in simulation, but must not expose an operational override that bypasses a blocked gate.
