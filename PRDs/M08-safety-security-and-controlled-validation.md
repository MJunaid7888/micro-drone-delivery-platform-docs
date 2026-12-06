# M08 Product Requirements — Safety, Security and Controlled Validation

## Goal
Validate software, vendor integration, aircraft procedures, compartment fail-closed behavior, cybersecurity and incident response in simulation and controlled site.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Unit/contract/integration regression
- Vendor simulator and HIL tests
- Bench compartment tests
- Controlled-site test with inert cargo
- Security and privacy assessment
- Emergency/incident drills
- Release gate evidence package

## Acceptance criteria
- [ ] AC-M08-01: All MUST acceptance tests pass
- [ ] AC-M08-02: Lost-link/low-battery scenarios follow vendor failsafes
- [ ] AC-M08-03: Geofence and weather blocks verified
- [ ] AC-M08-04: Compartment interlock passes negative tests
- [ ] AC-M08-05: Security review and privacy review signed
- [ ] AC-M08-06: Safety case and operator procedures approved
- [ ] AC-M08-07: No unresolved critical defects

## Safety and policy constraints
- No public/pilot flight without written approval
- No bypass of manufacturer limits
- Critical hazard review signed
- Any uncertain result remains no-go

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
