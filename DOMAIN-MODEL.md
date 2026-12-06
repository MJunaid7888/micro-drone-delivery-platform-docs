# Domain Model

## Core entities

- **User / Role / Permission:** operator identities and access policy.
- **Customer / Recipient / IdentityProofingRecord:** customer account, intended recipient and a separate record of account/contact verification or approved legal-identity proofing.
- **FaceEnrollment / BiometricConsent / FaceVerificationAttempt / HandoverGrant:** customer-bound enrollment, explicit revocable consent, order-bound one-to-one face check and short-lived single-use handover authorization; biometric material remains segregated from ordinary profile data. OTP/QR is always an equivalent alternative.
- **Site / LandingZone / Geofence:** controlled operating places and geographic boundaries.
- **Aircraft / CapabilityProfile / VendorConnection:** approved aircraft and vendor interface metadata.
- **Inspection / MaintenanceRecord / BatteryRecord:** readiness and service evidence.
- **CargoItem / CargoPolicy / Compartment / PayloadModule:** approved cargo, secured enclosure and attachable box module with compatibility/attachment verification.
- **DeliveryOrder / Recipient / RecipientToken:** booking and single-use handover identity.
- **Mission / MissionPlan / OperatorApproval:** supervised flight job and approvals.
- **TelemetryEvent / PerceptionEvent / CommandRecord:** source events and command outcomes.
- **CustodyEvent / DeliveryProof:** chain-of-custody and completion.
- **Incident / Alert / AuditEvent:** exceptions and accountability.

## Relationship overview

```mermaid
erDiagram
  USER ||--o{ OPERATOR_APPROVAL : approves
  SITE ||--o{ LANDING_ZONE : contains
  AIRCRAFT ||--|| CAPABILITY_PROFILE : has
  AIRCRAFT ||--o{ MISSION : assigned_to
  DELIVERY_ORDER ||--o{ CARGO_ITEM : includes
  DELIVERY_ORDER ||--o{ MISSION : fulfilled_by
  MISSION ||--o{ TELEMETRY_EVENT : emits
  MISSION ||--o{ COMMAND_RECORD : receives
  MISSION ||--o{ CUSTODY_EVENT : records
  DELIVERY_ORDER ||--o| DELIVERY_PROOF : completes_with
  USER ||--o{ AUDIT_EVENT : performs
  AIRCRAFT ||--o{ MAINTENANCE_RECORD : maintained_by
```

## Modeling rules

- Persist source timestamps separately from ingestion timestamps.
- Store coordinates with explicit coordinate reference system and precision policy.
- Store only a hash/reference for recipient tokens; never persist reusable plaintext OTPs.
- Bind face enrollment to the actual customer account; store only a protected provider reference, consent and minimal verification outcome. Keep raw images/templates outside general application tables and use OTP/QR when the customer declines or cannot use biometrics. Legal identity requires separately approved identity proofing.
- Aircraft capability values must carry vendor/model/version provenance.
- No hard-coded flight performance values should exist without a capability-profile source.
- Audit records are append-only; corrections are new events with reason and actor.
