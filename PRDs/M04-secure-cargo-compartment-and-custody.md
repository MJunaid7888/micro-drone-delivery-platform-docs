# M04 Product Requirements — Secure Cargo Compartment and Custody

## Goal
Support approved benign cargo loading, sealing, compartment state, custody events and safe landed handover integration.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Cargo declaration and screening
- Attachable box-module registry, compatibility and ground-only attach/detach confirmation
- Compartment state adapter
- Load/seal/tamper events
- Landed-safe interlock contract
- Recipient token hashing and expiry
- Custody timeline and proof record

## Acceptance criteria
- [ ] AC-M04-01: Only approved benign cargo can be accepted
- [ ] AC-M04-02: Unknown/prohibited items are blocked
- [ ] AC-M04-03: Payload values checked against vendor capability profile
- [ ] AC-M04-07: Box module compatibility, attachment status and preflight inspection are verified; unknown status blocks dispatch
- [ ] AC-M04-04: Compartment remains locked in-flight/unknown state
- [ ] AC-M04-05: Recipient authentication is single-use QR/OTP
- [ ] AC-M04-06: No mid-air release operation exists

## Safety and policy constraints
- Hardware must fail closed where supported
- No raw token in database/log
- No airdrop endpoint or UI
- Cargo limit sourced from manufacturer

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
