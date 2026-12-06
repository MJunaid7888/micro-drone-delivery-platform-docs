# M02 Technical Requirements — Aircraft Adapter, Simulation and Telemetry

## Technical objective
Implement adapter interface, simulator adapter, telemetry ingress, source/freshness validation, command audit and health monitoring.

## Components / implementation tasks
1. Adapter SDK boundary
2. Aircraft registry and capability profile
3. Telemetry event envelope
4. Freshness and sequence handling
5. Command state and idempotency
6. Integration health and sandbox separation

## Required technical behavior
- No arbitrary raw command endpoint
- Unknown acknowledgement is not success
- Cloud is not flight safety loop
- Vendor limits are sourced and versioned
- Use versioned schemas and UTC timestamps.
- Enforce RBAC and server-side validation for every state-changing request.
- Add idempotency and correlation IDs to operations that can be retried.
- Preserve source timestamp, received timestamp and integration provenance.
- Keep simulator and production credentials and aircraft identities isolated.

## Acceptance tests
- [ ] TEST-M02-01: Simulator can register aircraft and stream telemetry
- [ ] TEST-M02-02: Vendor adapter passes contract tests
- [ ] TEST-M02-03: Stale/out-of-order data is handled safely
- [ ] TEST-M02-04: Command requests and acknowledgements are correlated
- [ ] TEST-M02-05: Production aircraft cannot be reached from simulation
- [ ] TEST-M02-06: Aircraft native failsafe behavior is documented

## Data and API impact
Update the domain model, data dictionary, OpenAPI contract, events and audit model where required. Database migrations must be reversible where practical and must never delete mission/custody/audit history as a side effect.

## Observability
Expose health, error rate, event lag, stale data, failed commands, denied policy gates and alert delivery. Include correlation IDs in logs; do not log secrets, raw OTPs or unnecessary personal data.

## Handoff gates
All milestone-specific tests pass; known limitations are documented; no critical safety/security defect remains; the product owner and relevant technical/safety owner approve the handoff.
