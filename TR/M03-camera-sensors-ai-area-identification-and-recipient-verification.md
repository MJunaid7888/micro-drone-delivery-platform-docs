# M03 Technical Requirements — Cameras, Sensors, AI Area Identification and Recipient Verification

## Technical objective
Implement wide-field camera/sensor adapters, advisory delivery-area/landing-zone perception, and customer face enrollment plus order-bound one-to-one face verification through an approved identity-verification provider, with explicit consent, liveness, deletion and OTP/QR alternative.

## Components / implementation tasks
1. Camera and auxiliary sensor capability inventory, stream access and privacy controls
2. Advisory event schema for designated delivery-area and landing-zone observations
3. Landing-zone marker / geofence association and operator review
4. Perception health, confidence, event freshness and fallback
5. Customer account/identity binding and explicit face-enrollment consent lifecycle
6. Approved provider/SDK adapter and protected enrollment reference
7. Order-bound one-to-one verification, liveness result, signed callback and deletion/withdrawal workflow
8. OTP/QR alternative and controlled evaluation report

## Required technical behavior
- AI identifies only the pre-approved delivery/landing area; never persons or living targets
- No crowd/gallery search, watchlists, unknown-person matching, persistent tracking or in-flight face recognition
- Customer face verification is supported for enrolled recipients, requires explicit active consent and is available only at the stationary landed handover station; each customer may choose OTP/QR instead
- AI cannot issue commands or unlock cargo
- False negatives do not certify a site safe
- No accuracy claims without measured evidence
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M03-01: Camera/sensor timestamps, health and access controls are enforced
- [ ] TEST-M03-02: Delivery-area recognition is restricted to approved zones and cannot identify persons
- [ ] TEST-M03-03: Perception is advisory; uncertainty and operator fallback are enforced
- [ ] TEST-M03-04: One-to-one face verification requires consent and a landed handover state
- [ ] TEST-M03-05: Crowd/watchlist/unknown-person search and in-flight biometric checks are rejected
- [ ] TEST-M03-06: Consent withdrawal, deletion and OTP/QR fallback are validated
- [ ] TEST-M03-07: Controlled test report supports any published performance claim

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
