# M01 Product Requirements — Discovery, Compliance and Product Baseline

## Goal
Confirm client use case, operating jurisdiction, site, cargo policy, aircraft shortlist, vendor API access, roles, acceptance metrics and safety ownership.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Discovery workshops and decision log
- Site and geofence discovery
- Regulatory approval record model
- Aircraft vendor capability intake
- Cargo taxonomy and prohibited-item policy
- Risk and acceptance baseline

## Acceptance criteria
- [ ] AC-M01-01: Client-approved use-case and site statement
- [ ] AC-M01-02: Jurisdiction checklist completed by qualified adviser
- [ ] AC-M01-03: Aircraft shortlist with vendor evidence
- [ ] AC-M01-04: Cargo allowlist/prohibited policy approved
- [ ] AC-M01-05: Roles and operating responsibilities agreed
- [ ] AC-M01-06: Open TBDs and go/no-go decisions recorded

## Safety and policy constraints
- No aircraft physical limits invented
- Live-flight disabled
- Unknown legal/site status blocks future launch
- Every assumption has owner and due date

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
