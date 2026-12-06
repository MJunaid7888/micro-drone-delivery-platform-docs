# M06 Product Requirements — Delivery Orders, Recipient and Handover Workflow

## Goal
Complete dispatcher order management, recipient notifications, delivery tracking and landed recipient cargo retrieval.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Dispatcher order screens
- Cargo policy and screening
- Recipient notice, customer-bound one-to-one face verification for opted-in enrolled recipients, and equivalent QR/OTP alternative
- Landed-state verification
- Bay access authorization
- Proof, exception, retry and return flows

## Acceptance criteria
- [ ] AC-M06-01: Order lifecycle works end-to-end in simulation
- [ ] AC-M06-02: Recipient token is delivery/site/time-bound
- [ ] AC-M06-03: Invalid/replayed token is denied
- [ ] AC-M06-04: Actual customer face verification is bound to the delivery recipient, consented, liveness-checked, one-to-one and handover-only; OTP/QR alternative works
- [ ] AC-M06-05: Bay unlock checks landed-safe state, verification grant, cargo interlocks and operator policy; a face match alone cannot unlock
- [ ] AC-M06-06: Unavailable recipient triggers secure exception/return
- [ ] AC-M06-07: Delivery proof and failed handover are auditable

## Safety and policy constraints
- No general biometric identification or surveillance; customer face verification is 1:1 against the enrolled recipient for this order, with active consent, only at landed handover; OTP/QR remains an equivalent alternative
- No unlock while airborne or uncertain
- Avoid storing unnecessary recipient/biometric data; consent, deletion and OTP/QR fallback are mandatory
- Token cannot be replayed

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
