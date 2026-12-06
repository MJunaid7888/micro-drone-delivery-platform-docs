# Test and Validation Strategy

## Test levels

1. Unit tests: policy gates, state transitions, token validation, idempotency and RBAC.
2. Contract tests: vendor adapter schemas, telemetry normalization, command acknowledgement and webhook security.
3. Integration tests: API/database/queue/notification/object storage.
4. Hardware-in-the-loop or vendor simulator tests: command lifecycle and telemetry behavior.
5. Bench tests: compartment sensors, lock state reporting and fail-closed behavior without flight.
6. Simulation tests: geofence, route/site, weather boundary, stale telemetry, link loss and mission state reconciliation.
7. Controlled-site tests: qualified operator, approved test site, inert benign cargo, exclusion area and emergency crew.
8. Pilot acceptance: signed safety case, regulatory permission, operational procedures and incident drills.

## Mandatory negative tests

- Unregistered aircraft cannot be assigned.
- Expired/failed inspection blocks dispatch.
- Stale or contradictory health/telemetry blocks launch.
- Unknown airspace/site/weather state blocks launch.
- Prohibited or unknown cargo is rejected.
- Declared cargo above vendor capability profile is blocked.
- Unassigned/unqualified operator cannot authorize launch.
- Duplicate command does not create duplicate mission action.
- Unknown command acknowledgement is not treated as success.
- Lost cloud link does not replace or disable aircraft native failsafe.
- In-flight/unknown aircraft state never unlocks compartment.
- Expired/replayed/wrong-site recipient token is rejected.
- Camera/perception failure is surfaced and falls back to operator procedure.
- Customer face verification must prove the enrolled customer bound to the order using consented 1:1 matching and provider liveness at the landed handover station; tests must reject wrong-recipient matches, revoked consent, failed liveness, replay, wrong-site use, airborne use, crowd/gallery search, watchlists and unknown-person identification. OTP/QR alternative must work whenever face verification is declined, unavailable or fails. A face match alone must not unlock cargo.
- No mid-air release/airdrop route, command or UI exists.

## Test evidence

Each test report records build/version, aircraft model/firmware where relevant, site/simulator profile, test operator, preconditions, steps, expected/actual result, telemetry/log references, defects and sign-off. Real-flight tests require authorization and a controlled test plan.
