# M08 Technical Requirements — Safety, Security and Controlled Validation

## Technical objective
Run full validation matrix, safety case, penetration/security review, operational drills, vendor sign-off and release decision workflow.

## Components / implementation tasks
1. Unit/contract/integration regression
2. Vendor simulator and HIL tests
3. Bench compartment tests
4. Controlled-site test with inert cargo
5. Security and privacy assessment
6. Emergency/incident drills
7. Release gate evidence package

## Required technical behavior
- No public/pilot flight without written approval
- No bypass of manufacturer limits
- Critical hazard review signed
- Any uncertain result remains no-go
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M08-01: All MUST acceptance tests pass
- [ ] TEST-M08-02: Lost-link/low-battery scenarios follow vendor failsafes
- [ ] TEST-M08-03: Geofence and weather blocks verified
- [ ] TEST-M08-04: Compartment interlock passes negative tests
- [ ] TEST-M08-05: Security review and privacy review signed
- [ ] TEST-M08-06: Safety case and operator procedures approved
- [ ] TEST-M08-07: No unresolved critical defects

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
