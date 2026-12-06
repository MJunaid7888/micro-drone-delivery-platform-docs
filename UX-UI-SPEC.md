# UX / UI Specification

## UX principles

- Safety state and uncertainty are always visible; never hide stale telemetry behind a normal-looking map marker.
- Use plain language for aircraft, mission, cargo and approval status.
- Differentiate advisory AI detections from authoritative aircraft/vendor states.
- Critical actions require confirmation, role checks and a recorded reason.
- Responsive desktop-first operator console; recipient handover screen is mobile-friendly and minimal.

## Primary navigation

1. Overview
2. Live Operations
3. Deliveries
4. Missions
5. Aircraft & Batteries
6. Sites & Geofences
7. Cargo Policies
8. Alerts & Incidents
9. Maintenance
10. Reports
11. Users & Roles
12. Integrations & Settings
13. Audit Log

## Screen inventory

| Screen | Main content | Critical interaction |
|---|---|---|
| Overview dashboard | Aircraft readiness, active missions, deliveries, alerts, integration health | Drill into active exception |
| Live operations | Map/site, aircraft status, telemetry age, mission phase, safe actions | Operator-approved supported action |
| Delivery list/detail | Recipient, cargo declaration, status, window, screening result | Accept/reject/assign |
| Cargo screening | Category, declared mass/size, policy version, review notes | Reject or accept within policy |
| Mission preflight | Checklist, aircraft, route, geofence, weather, operator and risk gates | Explicit approve/launch request |
| Aircraft detail | Vendor/model, status, capability source, inspection, maintenance | Ground/return to service with authorized actor |
| Customer face enrollment | Account/identity status, purpose notice, explicit consent, provider enrollment status, withdraw/delete controls | Enroll only after affirmative consent; no face enrollment without account binding |
| Handover station | Landed-safe status, order/customer confirmation, face verification with liveness through customer app/ground terminal, QR/OTP alternative and clear privacy notice | Verify only the enrolled customer bound to this order; backend checks all interlocks before handover |
| Alerts/incidents | Severity, source, acknowledgement, timeline | Acknowledge/escalate/create incident |
| Maintenance | Checklist, defects, battery and service record | Ground aircraft or close service item |
| Admin settings | Roles, retention, integrations, sites and policy versions | Privileged change with audit |

## Status semantics

Every live status displays `last updated` and freshness class. States: `CURRENT`, `DELAYED`, `STALE`, `UNKNOWN`, `CONFLICTED`. A stale/unknown state must be visually prominent and block related critical actions.

## No-go UI rules

No UI for crowd biometric search, watchlists, unknown-person identification, human targeting, weapon payload, airdrop or bypassing flight safety interlocks. The only face-verification UI is customer enrollment and consent management plus the consented one-to-one verification flow for the actual recipient at the landed handover station; operators see only normalized status, not biometric material or match scores. No hidden “force unlock” or “ignore geofence” action. An emergency procedure is separate, role-restricted and defined in the approved operating manual.


Detailed customer face enrollment, verification, API, privacy and acceptance requirements: see `RECIPIENT-FACE-VERIFICATION-SPEC.md`.
