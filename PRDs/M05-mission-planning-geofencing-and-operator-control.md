# M05 Product Requirements — Mission Planning, Geofencing and Operator Control

## Goal
Create mission drafts using approved sites/geofences and operating windows, show route/context to operator and enforce preflight gates.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Mission and plan entities
- Pre-approved delivery-area / landing-zone registry and AI-assisted area identification
- Geofence/site integration
- Weather/permission gate interfaces
- Preflight checklist
- Operator approval workflow
- Safe action allowlist and state reconciliation

## Acceptance criteria
- [ ] AC-M05-01: Route outside approved geofence is blocked
- [ ] AC-M05-02: Unknown airspace/site permission is blocked
- [ ] AC-M05-03: Launch requires operator approval
- [ ] AC-M05-04: All mission commands are audited and acknowledged
- [ ] AC-M05-05: Hold/return/land behavior maps to vendor-supported operations
- [ ] AC-M05-06: State uncertainty prevents contradictory actions
- [ ] AC-M05-07: AI matches only an approved delivery/landing zone, reports obstruction/confidence status and requires operator review; flight-controller authority is preserved

## Safety and policy constraints
- No autonomous operation outside approved envelope
- No person or living-target identification; 'target area' means the designated delivery/landing zone
- No safety bypass
- No direct UI-to-aircraft control
- Flight controller remains authoritative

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
