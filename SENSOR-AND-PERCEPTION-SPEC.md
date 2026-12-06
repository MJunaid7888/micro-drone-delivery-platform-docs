# Sensor and Perception Specification

## Purpose

Translate the video labels **Wide Field Cameras**, **Tactical Sensors**, and **AI** into a supervised civilian delivery capability. The words "tactical sensors" are retained as source-video terminology only; the implemented sensor suite is for flight situational awareness, obstacle awareness, delivery-area assessment and safe landing. The video does not identify sensor models, ranges, accuracy or performance, so exact hardware remains TBD until the aircraft/vendor is selected.

## Required capability groups

### 1. Wide-field cameras — visual observation
- Provide the operator with a supported visual view for navigation context and mission awareness.
- Support preflight inspection of the designated landing/delivery area where the selected aircraft and approvals allow it.
- Apply privacy zones, access controls, camera-use indicators and retention rules.
- Do not use the in-flight wide-field camera to search for, identify or follow people.

### 2. Auxiliary / "tactical" sensors — sensor-based capabilities
- Integrate only sensors supported by the selected aircraft/vendor and approved for the operating environment.
- Provide situational-awareness signals such as aircraft state, altitude/position, proximity or obstacle observations, and environmental/landing-surface cues where supported.
- Show sensor identity, health, timestamp, freshness, confidence/quality and data source to the operator.
- Do not implement target acquisition, weapon guidance or person-selection functions.

### 3. AI-assisted delivery-area identification and landing
- Identify the pre-configured, approved delivery/landing area using authorized site markers, map/geofence context and supported visual/sensor cues.
- Assess the designated area for visible obstructions or conditions that require operator review.
- Present the proposed area, confidence, freshness and reasons for any warning to the operator.
- Provide advisory support to the manufacturer-supported landing workflow; the aircraft's approved flight controller remains authoritative.
- A model result alone never declares an area safe or authorizes approach, landing, take-off or cargo access. The operator may reject the proposed area and use the approved fallback procedure.
- The term **target area** in this project means only the pre-approved delivery/landing zone. It never means a person, animal, vehicle or other living target.

## Customer face verification — actual recipient, one-to-one

Customer face verification is a supported core capability for verifying that the person collecting a delivery is the enrolled customer already bound to that order. Each customer must explicitly opt in; participation is voluntary and OTP/QR remains an equivalent alternative. See `RECIPIENT-FACE-VERIFICATION-SPEC.md` for the complete workflow and contracts.

- Bind the customer account to a verified contact channel. If the client requires legal-identity confirmation, a separate approved identity-proofing/KYC process must be completed; face matching alone must not be described as government/legal identity verification.
- Obtain explicit, informed and revocable consent before enrollment and verification. Consent must not be preselected or required as the only way to receive a delivery.
- Perform 1:1 verification against the enrolled reference for the recipient already bound to the specific delivery; no 1:N gallery search, unknown-person search, crowd scanning or watchlists.
- Verification is available only after the aircraft is stationary at the approved handover point and authoritative landed-safe/safe-motor interlocks pass. Capture occurs through the customer's authenticated app or stationary ground terminal, not from the in-flight wide-field camera feed.
- Use provider-supported liveness/presentation-attack checks. The result is bound to the order, recipient, site, challenge and consent version, is short-lived and single-use.
- OTP/QR remains available as an equivalent alternative. Declining, failing or being unable to complete face verification must not deny access to an approved alternate handover method.
- Do not infer emotion, health, demographic traits or other sensitive attributes.
- Prefer an approved identity-verification provider. Raw face images and templates must not be retained by the application by default; any necessary protected reference requires encryption, segregated access, purpose limitation, consent withdrawal, deletion workflow and jurisdictional/legal approval.
- A face-match result never independently unlocks the cargo compartment; backend handover policy must also validate order/site binding, landed-safe evidence, custody, interlocks and required authorization.

## Payload and camera separation

The delivery box is a modular, attachable, vendor-approved cargo module for benign civilian items. Payload custody and compartment unlock are managed by the separate payload subsystem. Camera/perception output cannot open, release or alter the payload.

## Event contract

A perception event should include `event_id`, `aircraft_id`, `mission_id`, `sensor_id`, `observation_type`, `observed_at`, `received_at`, `confidence`, `quality`, `region_or_zone_reference`, `model_version` and `advisory_only=true`. Biometric handover events use a separate, minimal verification record containing delivery reference, consent reference, method, provider result reference, timestamp and outcome; do not place face images or templates in general telemetry events.

## Safety behavior

AI detections never independently authorize take-off, landing, payload access or flight command. Low confidence, stale frames, sensor disagreement or unavailable perception must be shown clearly and trigger the documented operator fallback. A designated landing zone must not be treated as clear solely because the model reports no obstacle. An uncertain face-verification result fails closed for that method and offers the configured OTP/QR path.

## Validation

Validate the sensor system in approved controlled environments for lighting, glare, rain/dust, motion blur, partial occlusion, reflective surfaces, sensor disconnect, timestamp drift, site-marker mismatch, model/version drift and false-positive/false-negative behavior. Validate face verification only for one-to-one enrolled-recipient use, explicit consent, presentation-attack/liveness assurance from the selected provider, false acceptance/rejection, consent withdrawal and OTP fallback. Do not publish an accuracy claim until measured on representative, documented data and independently reviewed.
