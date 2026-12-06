# M09 Product Requirements — Controlled Pilot and Production Operations

## Goal
Deploy the system for a limited approved pilot at the selected site with trained staff, approved aircraft and low-risk benign cargo.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Production deployment
- Secrets and access review
- Backup/restore and recovery drill
- Operator training and runbooks
- Limited delivery pilot
- KPI and incident review
- Post-pilot acceptance and next-phase plan

## Acceptance criteria
- [ ] AC-M09-01: Written permissions and insurance evidence recorded
- [ ] AC-M09-02: Production aircraft allowlist explicit
- [ ] AC-M09-03: Live operations enabled only by authorized release sign-off
- [ ] AC-M09-04: Daily readiness and incident processes active
- [ ] AC-M09-05: Pilot metrics and defects reviewed
- [ ] AC-M09-06: Rollback/stop-operation procedure tested

## Safety and policy constraints
- Start small and controlled
- VLOS-first unless separately authorized
- Stop operations on safety/data uncertainty
- Expansion requires new risk and approval review

## Dependencies
Complete the previous milestone and confirm all open decisions required by this milestone. Any unresolved aircraft, jurisdiction or site decision that affects real-flight safety blocks flight enablement; simulation work may continue.

## Out of scope
No feature that conflicts with `CONTRACTS.md`, `PRODUCT-SCOPE-AND-ASSUMPTIONS.md` or the Master PRD may be introduced under this milestone. Product behavior not specified by the video must be labelled as a new design requirement or assumption.

## Handoff package
- Implemented scope and linked requirement IDs.
- Test report covering positive and negative paths.
- API/schema/UI updates and updated documentation.
- Open defects, decisions and residual risks.
- Explicit go/no-go recommendation for the next milestone.
