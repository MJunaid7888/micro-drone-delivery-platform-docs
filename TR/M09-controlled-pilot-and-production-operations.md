# M09 Technical Requirements — Controlled Pilot and Production Operations

## Technical objective
Harden production, configure approved aircraft/site allowlists, establish monitoring, backup/restore, support, change control and pilot metrics.

## Components / implementation tasks
1. Production deployment
2. Secrets and access review
3. Backup/restore and recovery drill
4. Operator training and runbooks
5. Limited delivery pilot
6. KPI and incident review
7. Post-pilot acceptance and next-phase plan

## Required technical behavior
- Start small and controlled
- VLOS-first unless separately authorized
- Stop operations on safety/data uncertainty
- Expansion requires new risk and approval review
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M09-01: Written permissions and insurance evidence recorded
- [ ] TEST-M09-02: Production aircraft allowlist explicit
- [ ] TEST-M09-03: Live operations enabled only by authorized release sign-off
- [ ] TEST-M09-04: Daily readiness and incident processes active
- [ ] TEST-M09-05: Pilot metrics and defects reviewed
- [ ] TEST-M09-06: Rollback/stop-operation procedure tested

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
