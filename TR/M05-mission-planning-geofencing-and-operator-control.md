# M05 Technical Requirements — Mission Planning, Geofencing and Operator Control

## Technical objective
Implement mission state machine, site/geofence versioning, designated delivery-area identification, advisory landing-zone assessment, deterministic policy checks, operator approval and vendor-safe action boundary.

## Components / implementation tasks
1. Mission and plan entities
2. Approved delivery-area / landing-zone registry and marker association
3. Geofence/site integration
4. Advisory AI perception event and obstruction assessment contract
5. Weather/permission gate interfaces
6. Preflight checklist and operator review of landing-area assessment
7. Operator approval workflow
8. Safe action allowlist and state reconciliation

## Required technical behavior
- No autonomous operation outside approved envelope
- No person or living-target identification; 'target area' means the designated delivery/landing zone
- No safety bypass
- No direct UI-to-aircraft control
- Flight controller remains authoritative
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M05-01: Route outside approved geofence is blocked
- [ ] TEST-M05-02: Unknown airspace/site permission is blocked
- [ ] TEST-M05-03: Launch requires operator approval
- [ ] TEST-M05-04: All mission commands are audited and acknowledged
- [ ] TEST-M05-05: Hold/return/land behavior maps to vendor-supported operations
- [ ] TEST-M05-06: State uncertainty prevents contradictory actions
- [ ] TEST-M05-07: AI can only identify configured landing zones, cannot identify people and cannot autonomously authorize landing

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
