# Cross-Cutting Contracts

This file wins if another document conflicts with it.

## Safety contracts

- Civilian, benign cargo only.
- No weapons, explosives, harmful substances, human targeting, crowd biometric search, watchlists, unknown-person identification or mid-air release. Customer face verification is a supported core delivery capability but is voluntary per customer, explicit-consent, 1:1 against the actual enrolled recipient for the order, liveness-checked and landed-handover-only; OTP/QR remains an equivalent alternative.
- Recipient access only after authoritative landed-safe state, valid single-use token and authorization.
- Unknown/stale/conflicting safety state blocks the related operation.
- Aircraft-native failsafes remain authoritative; cloud is not a flight-control safety loop.
- Human operator approval and oversight are mandatory in the first pilot.

## Technical contracts

- Backend is source of truth for business state and policy.
- Browser never directly calls aircraft vendor APIs.
- Vendor adapter is the only permitted aircraft command boundary.
- All commands are allowlisted, authenticated, authorized, idempotent and correlated.
- Command acknowledgement is distinct from command request; unknown acknowledgement is not success.
- All timestamps UTC; source and received times both stored.
- PostgreSQL is transactional system of record; Redis is non-authoritative.
- Simulation and production aircraft identities/credentials are isolated.

## Data contracts

Every telemetry/perception event includes source, source timestamp, received timestamp, schema version and correlation reference. Every cargo custody transition is auditable. Recipient tokens are hashed, time/site/delivery-bound and single-use. No raw OTP or secrets in logs.

## AI contracts

AI may identify a pre-approved delivery/landing area, assess visible obstructions, classify permitted non-person obstacles and assist operator awareness after validation. AI may not autonomously authorize take-off/landing, identify or target people, unlock payload, bypass geofence, change cargo policy or issue flight commands. The approved vendor flight controller and authorized operator retain flight authority. Confidence and observation age must be visible.

## UI contracts

Show freshness/uncertainty. Critical actions require role authorization, confirmation and audit. No hidden safety bypass. Face verification is limited to the actual enrolled customer already bound to the order at the landed handover station; it is never used for general surveillance, crowd identification or targeting. A face match alone never unlocks cargo.
