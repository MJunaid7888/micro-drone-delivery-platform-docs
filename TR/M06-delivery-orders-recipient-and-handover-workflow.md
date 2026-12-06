# M06 Technical Requirements — Delivery Orders, Recipient and Handover Workflow

## Technical objective
Implement order APIs, recipient contact abstraction, notification adapters, single-use QR/OTP tokens, customer face-enrollment/consent APIs, order-bound one-to-one face verification with liveness and provider callbacks, handover authorization and proof-of-delivery.

## Components / implementation tasks
1. Dispatcher order screens
2. Cargo policy and screening
3. Recipient notice and QR/OTP
4. Customer account/identity binding, explicit consent and face enrollment lifecycle
5. Order-bound one-to-one verification attempt, liveness result and provider callback
6. Short-lived single-use handover grant with independent landed-safe and bay interlock validation
7. Landed-state verification
8. Bay access authorization
9. Proof, exception, retry and return flows

## Required technical behavior
- No general biometric identification or surveillance; verify only the enrolled customer already bound to this delivery using consented 1:1 comparison at landed handover; customer can choose OTP/QR instead
- No unlock while airborne or uncertain
- Avoid storing unnecessary recipient/biometric data; consent, deletion and OTP/QR fallback are mandatory
- Token cannot be replayed
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M06-01: Order lifecycle works end-to-end in simulation
- [ ] TEST-M06-02: Recipient token is delivery/site/time-bound
- [ ] TEST-M06-03: Invalid/replayed token is denied
- [ ] TEST-M06-04: Bay unlock checks landed-safe state and operator policy
- [ ] TEST-M06-05: Unavailable recipient triggers secure exception/return
- [ ] TEST-M06-06: Delivery proof and failed handover are auditable
- [ ] TEST-M06-07: The correct enrolled customer can verify only for their bound order after landed-safe state; another face, revoked consent, failed liveness, replay, wrong site and airborne state are rejected
- [ ] TEST-M06-08: OTP/QR alternative remains usable after face-verification decline, failure or provider outage
- [ ] TEST-M06-09: Face match alone cannot open the compartment; backend re-checks every handover interlock

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
