# M01 Technical Requirements — Discovery, Compliance and Product Baseline

## Technical objective
Create decision register, site/jurisdiction model, aircraft capability evidence store, baseline policies, environment skeleton and release-gate configuration.

## Components / implementation tasks
1. Discovery workshops and decision log
2. Site and geofence discovery
3. Regulatory approval record model
4. Aircraft vendor capability intake
5. Cargo taxonomy and prohibited-item policy
6. Risk and acceptance baseline

## Required technical behavior
- No aircraft physical limits invented
- Live-flight disabled
- Unknown legal/site status blocks future launch
- Every assumption has owner and due date
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M01-01: Client-approved use-case and site statement
- [ ] TEST-M01-02: Jurisdiction checklist completed by qualified adviser
- [ ] TEST-M01-03: Aircraft shortlist with vendor evidence
- [ ] TEST-M01-04: Cargo allowlist/prohibited policy approved
- [ ] TEST-M01-05: Roles and operating responsibilities agreed
- [ ] TEST-M01-06: Open TBDs and go/no-go decisions recorded

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
