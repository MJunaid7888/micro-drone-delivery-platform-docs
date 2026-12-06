# AI Coding Agent Instructions

You are implementing a civilian, non-weaponized micro-drone delivery platform from this documentation. This repository contains specifications only.

## Required reading order

1. `README.md`
2. `.agents/rules/01-safety-and-scope.md`
3. `CONTRACTS.md`
4. `ARCHITECTURE.md`
5. `MASTER-PRD.md` and `MASTER-TRD.md`
6. `PRODUCT-SCOPE-AND-ASSUMPTIONS.md`
7. Active milestone PRD and TR only

## Mandatory constraints

- Do not implement weapons, explosives, harmful payloads, person-targeting, crowd biometric search, watchlists, unknown-person identification, persistent individual tracking, covert surveillance or aerial cargo release.
- Implement customer face verification as a supported delivery capability: explicit opt-in enrollment, one-to-one comparison only against the actual customer bound to the order, provider-supported liveness, and use only at a stationary landed handover point. Participation is voluntary and OTP/QR is an equivalent alternative. No crowd/gallery search or in-flight biometric capture.
- AI may identify the pre-approved delivery/landing area and provide advisory landing-zone assessment; it must never identify or target a person. The approved flight controller and authorized operator retain landing authority.
- Cargo is benign, secured and retrieved only after landing at an approved handover point.
- Use a vendor-supported aircraft integration; do not invent a flight controller or bypass manufacturer safeguards.
- Do not send arbitrary raw commands from browser to aircraft.
- The AI/ML layer is advisory only. It cannot authorize flight, change policy, unlock cargo or issue commands.
- Unknown/stale/conflicted critical state fails closed.
- Do not invent aircraft mass, range, endurance, speed, battery, payload or weather limits. Read them from the selected manufacturer profile and label unresolved values TBD.
- Keep simulation and production segregated; live flight defaults off.
- Add tests for negative and fail-safe cases, not just happy paths.

## Implementation discipline

Work only on the active milestone. Preserve requirement IDs. Update API/data contracts and traceability. Never claim a milestone passes without test evidence. Escalate unclear vendor/regulatory/safety behavior as a decision item rather than guessing.
