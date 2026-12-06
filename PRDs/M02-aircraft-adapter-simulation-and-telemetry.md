# M02 Product Requirements — Aircraft Adapter, Simulation and Telemetry

## Goal
Integrate one selected manufacturer-supported aircraft interface in simulator/staging, normalize aircraft state and telemetry, and establish command acknowledgement handling.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Adapter SDK boundary
- Aircraft registry and capability profile
- Telemetry event envelope
- Freshness and sequence handling
- Command state and idempotency
- Integration health and sandbox separation

## Acceptance criteria
- [ ] AC-M02-01: Simulator can register aircraft and stream telemetry
- [ ] AC-M02-02: Vendor adapter passes contract tests
- [ ] AC-M02-03: Stale/out-of-order data is handled safely
- [ ] AC-M02-04: Command requests and acknowledgements are correlated
- [ ] AC-M02-05: Production aircraft cannot be reached from simulation
- [ ] AC-M02-06: Aircraft native failsafe behavior is documented

## Safety and policy constraints
- No arbitrary raw command endpoint
- Unknown acknowledgement is not success
- Cloud is not flight safety loop
- Vendor limits are sourced and versioned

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
