# Payload and Delivery Specification

## Purpose

Preserve the video/client requirement for an attachable box-style payload while defining it as a secured, modular cargo compartment used only for approved, benign civilian deliveries.

## Allowed use cases

- Documents and small business packages.
- Approved, non-hazardous medical supplies where temperature, chain-of-custody and local rules are satisfied.
- Small consumer parcels that meet aircraft manufacturer limits and site policy.

Examples are not automatic approvals. The client must maintain a reviewed cargo allowlist and a prohibited-item catalogue for the operating jurisdiction.

## Prohibited cargo and behavior

Weapons, ammunition, explosives, incendiaries, harmful chemicals, controlled hazardous materials, animals, people, items designed to injure or damage, and any undeclared/unknown item are prohibited. No mid-air release, airdrop, remote release while airborne or release above a person, vehicle, public road or crowd is permitted.

## Payload bay requirements

- The bay must be a manufacturer-approved or manufacturer-compatible cargo enclosure for the selected aircraft.
- Cargo mass, dimensions and centre-of-gravity impact must remain within the aircraft vendor's published limits. Values are TBD until an aircraft is selected.
- Cargo must be contained, secured and protected from unintended access during flight.
- Door/lock state should be sensed and reported where hardware supports it.
- The bay must default to locked on power loss, uncertain state, invalid authorization or communications failure where the hardware design permits.
- The application must not issue an unlock command until all handover interlocks are satisfied.
- Cargo is retrieved by the recipient after the aircraft has landed at an approved site and reached a verified safe state.

## Attach / detach and box-status requirements

- Represent the delivery box as a replaceable module in the aircraft capability profile; the exact attachment interface must be selected and approved by the aircraft manufacturer or a qualified integrator.
- Support ground-only load/attach confirmation before preflight and ground-only removal after the aircraft is in a verified safe state.
- Record module identity, compatibility profile, inspection status, attachment-confirmation status, cargo declaration and seal/lock state.
- If the aircraft/vendor exposes a reliable attachment or latch status, ingest it as authoritative hardware telemetry; otherwise require a documented operator inspection and do not invent an electronic sensor.
- Block dispatch if the box is incompatible, unverified, damaged, over the vendor-approved mass/volume envelope, or its status is unknown.
- Do not define mechanical construction dimensions, fastener selection or aircraft structural modifications until the exact aircraft and vendor-approved payload interface are confirmed.

## Handover interlocks

The backend authorizes bay access only when all conditions are true:

1. Mission is associated with the requested delivery and correct aircraft.
2. Aircraft reports landed at the configured handover zone.
3. Aircraft reports safe/motor state according to vendor capability.
4. Operator or approved site procedure authorizes handover.
5. The actual customer bound to the order completes consented one-to-one face verification with required liveness, or chooses the equivalent delivery-bound QR/OTP method, at the stationary handover point.
6. Verification is single-use, within the validity window and expected site geofence; face verification is against the enrolled customer already bound to the delivery and never a gallery/watchlist search.
7. No tamper, safety or incident hold is active.

If any field is missing, stale, contradictory or unknown, the bay remains locked and the system records a denied attempt.

## Custody lifecycle

`DECLARED → SCREENED → ACCEPTED → LOADED → SEALED → IN_TRANSIT → LANDED → RECIPIENT_AUTHENTICATED → BAY_ACCESS_AUTHORIZED → RETRIEVED → DELIVERED`

Exception states include `REJECTED`, `LOAD_MISMATCH`, `TAMPER_HOLD`, `RECIPIENT_UNAVAILABLE`, `TOKEN_INVALID`, `RETURN_REQUIRED` and `INCIDENT_HOLD`.

## Delivery proof

Record delivery ID, mission ID, aircraft ID, cargo reference, site/handover point, token reference (never raw token), event timestamps, bay state, operator ID and recipient confirmation. Store only minimal evidence. Photograph capture is optional and requires a clear privacy/retention policy. Customer face verification is a separate explicit-consent, one-to-one handover process and must not be repurposed as general camera evidence. The platform stores only minimal consent/result references, not raw face captures by default.

## Payload configuration fields

- `cargo_category` and `declared_contents` (restricted text; avoid unnecessary sensitive detail)
- `declared_mass`, `dimensions`, `handling_profile`
- `allowlist_policy_version`, `screening_result`, `reviewer_id`
- `aircraft_capability_profile_id`, `vendor_payload_limit_reference`
- `compartment_id`, `module_id`, `attachment_state`, `attachment_verified`, `lock_state`, `door_state`, `tamper_state`
- `recipient_token_id`, `verification_method`, `consent_ref` (when biometric verification is used), `token_issued_at`, `token_expires_at`, `handover_site_id`

Numeric limits are configuration values sourced from the selected aircraft manufacturer and approved operating procedure; do not invent defaults.
