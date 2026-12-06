# M07 Product Requirements — Operations Dashboard, Alerts and Evidence

## Goal
Provide reliable operator dashboard, mission timeline, aircraft health, alerting, maintenance views and traceable records.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Overview and live operations
- Alert rules and notifications
- Audit/event timeline
- Maintenance and battery records
- Reports and service metrics
- Retention and evidence access

## Acceptance criteria
- [ ] AC-M07-01: Dashboard displays freshness and state uncertainty
- [ ] AC-M07-02: Critical alerts are delivered and acknowledged
- [ ] AC-M07-03: Mission timeline reconstructs events
- [ ] AC-M07-04: Audit records are append-only to application roles
- [ ] AC-M07-05: Maintenance hold blocks aircraft assignment
- [ ] AC-M07-06: Evidence access and export are audited

## Safety and policy constraints
- No misleading green status for stale data
- No secrets/OTP in logs
- Access limited by role
- Retention schedule approved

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
