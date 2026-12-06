# M03 Product Requirements — Cameras, Sensors, AI Area Identification and Recipient Verification

## Goal
Deliver wide-field visual observation, approved auxiliary sensor awareness, AI-assisted identification/assessment of the designated delivery area, and the customer face-enrollment/one-to-one verification capability for actual delivery-recipient authentication. Customer participation is voluntary with OTP/QR alternative.

## Users and outcomes
The milestone primarily serves the platform owner, dispatcher, remote pilot/operator, safety officer, maintenance technician and recipient as relevant to the scope. Each capability must be usable, auditable and consistent with the master PRD.

## Product scope
- Wide-field camera capability and access/retention controls
- Auxiliary/tactical-labelled civilian sensor inventory and health
- AI advisory identification of the approved delivery/landing area and obstruction cues
- Operator-reviewed landing-area assessment, confidence and fallback
- Customer identity/account binding, explicit face-enrollment consent, approved provider integration, liveness result, deletion/withdrawal and one-to-one matching against the customer already bound to the order; OTP/QR alternative
- Controlled dataset and evaluation report

## Acceptance criteria
- [ ] AC-M03-01: Camera and auxiliary sensor health, timestamps and access controls are visible
- [ ] AC-M03-02: AI identifies only the pre-approved delivery/landing zone and reports confidence/obstructions; it never identifies or targets people
- [ ] AC-M03-03: An enrolled customer can complete explicit-consent, one-to-one face verification for their bound delivery after landed-safe checks; OTP/QR remains an equivalent alternative
- [ ] AC-M03-04: Crowd search, watchlists, unknown-person matching and persistent tracking are rejected
- [ ] AC-M03-05: Sensor disconnection/staleness is visible
- [ ] AC-M03-06: Perception is advisory and uncertainty displayed
- [ ] AC-M03-07: Operator fallback is documented
- [ ] AC-M03-08: Enrollment, account/identity binding policy, consent withdrawal, provider deletion, liveness, false-match rejection and OTP fallback are tested
- [ ] AC-M03-09: Controlled test report supports any published performance claim

## Safety and policy constraints
- No human-targeting, crowd biometric search or watchlist matching
- Face verification is one-to-one, consented, customer-bound and performed at the stationary landed handover station; participation remains voluntary
- AI may identify only the approved delivery/landing area; it cannot issue commands or unlock cargo
- False negatives do not certify a site safe
- No accuracy claims without measured evidence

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
