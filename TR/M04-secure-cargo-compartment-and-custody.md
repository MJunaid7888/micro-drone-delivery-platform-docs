# M04 Technical Requirements — Secure Cargo Compartment and Custody

## Technical objective
Implement cargo policy engine, compartment adapter, landed-safe interlocks, token-bound handover authorization and custody ledger.

## Components / implementation tasks
1. Cargo declaration and screening
2. Attachable box-module registry and compatibility/attachment verification
3. Compartment state adapter
3. Load/seal/tamper events
4. Landed-safe interlock contract
5. Recipient token hashing and expiry
6. Custody timeline and proof record

## Required technical behavior
- Hardware must fail closed where supported
- No raw token in database/log
- No airdrop endpoint or UI
- Cargo limit sourced from manufacturer
- Box attachment compatibility and status must be vendor-approved; unverified/unknown attachment blocks dispatch
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M04-01: Only approved benign cargo can be accepted
- [ ] TEST-M04-02: Unknown/prohibited items are blocked
- [ ] TEST-M04-03: Payload values checked against vendor capability profile
- [ ] TEST-M04-07: Incompatible, damaged or unverified box attachment blocks dispatch
- [ ] TEST-M04-04: Compartment remains locked in-flight/unknown state
- [ ] TEST-M04-05: Recipient authentication is single-use QR/OTP
- [ ] TEST-M04-06: No mid-air release operation exists

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
