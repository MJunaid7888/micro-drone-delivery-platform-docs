# M07 Technical Requirements — Operations Dashboard, Alerts and Evidence

## Technical objective
Implement realtime gateway, alert rules, notification delivery, audit/evidence service, dashboards, retention and maintenance workflows.

## Components / implementation tasks
1. Overview and live operations
2. Alert rules and notifications
3. Audit/event timeline
4. Maintenance and battery records
5. Reports and service metrics
6. Retention and evidence access

## Required technical behavior
- No misleading green status for stale data
- No secrets/OTP in logs
- Access limited by role
- Retention schedule approved
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M07-01: Dashboard displays freshness and state uncertainty
- [ ] TEST-M07-02: Critical alerts are delivered and acknowledged
- [ ] TEST-M07-03: Mission timeline reconstructs events
- [ ] TEST-M07-04: Audit records are append-only to application roles
- [ ] TEST-M07-05: Maintenance hold blocks aircraft assignment
- [ ] TEST-M07-06: Evidence access and export are audited

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
