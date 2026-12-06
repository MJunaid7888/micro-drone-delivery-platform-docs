# Privacy and Data Governance

## Principles

Purpose limitation, data minimization, transparency, retention limits, role-based access, explicit consent for customer face verification and secure deletion. The system is a delivery service, not a personal surveillance system.

## Camera and sensor privacy

- Wide-field cameras are used for flight context, obstacle awareness, designated delivery-area inspection and operator situational awareness.
- Auxiliary / video-labelled "tactical" sensors are used only for approved civilian flight and landing safety functions.
- Do not use in-flight camera feeds for crowd scanning, person identification, watchlists, persistent person tracking or human targeting.
- Apply privacy zones and camera-disable/mask policies for sensitive areas; show camera-use indicators where practical.
- Avoid recording when not needed; prefer transient processing on the aircraft/device where supported.
- If a safety incident requires image retention, restrict access, record the reason and apply a documented retention period.

## Customer face verification — actual recipient, strict one-to-one use

Face verification is a supported core delivery capability for checking that the person collecting a parcel is the enrolled customer already bound to that order. Each customer must explicitly opt in; face verification is never compulsory and OTP/QR remains an equivalent alternative. It compares a live recipient sample only with that recipient's enrolled reference. It must not identify unknown persons, search a gallery, scan crowds, support watchlists or operate during flight. See `RECIPIENT-FACE-VERIFICATION-SPEC.md` for the full workflow.

- Bind enrollment to the customer account and delivery recipient record. Verify account control; use a separate approved identity-proofing/KYC step if the client needs legal-identity assurance.
- Obtain explicit, informed and revocable consent before enrollment and each verification processing event where required. Record consent version, purpose, timestamp, notice version and withdrawal.
- Offer OTP/QR as an equivalent alternative without penalty; customer must still be able to receive the delivery if face verification is declined or unavailable.
- Do not use face data for any purpose other than the specific delivery verification.
- Do not infer emotion, health, demographic traits or other sensitive attributes.
- Prefer an approved identity-verification provider with segregated biometric storage and avoid retaining raw face images or templates in the application. If a protected biometric template/reference is necessary, encrypt it, restrict access, separate it from general operational data, audit every access and provide deletion/consent-withdrawal handling.
- Define retention and deletion periods only after the operating jurisdiction and provider contract have been reviewed. Do not retain biometric data indefinitely.
- A positive match does not itself unlock the cargo box; the system must also verify landed-safe state, valid delivery, compartment interlocks and required authorization.

## Personal data

Collect only information required for delivery, recipient notification and the consented customer verification flow. Store recipient references and contact channels rather than unnecessary identity documents. OTP values are never stored in plaintext. Logs must not contain raw face data, biometric templates, full phone numbers, secrets or raw tokens.

## Retention schedule (proposed; jurisdiction and contract review required)

| Data | Proposed handling |
|---|---|
| Recipient OTP | Store hash/reference only; expire and consume promptly |
| Routine camera frames | Do not persist by default; short-lived buffer only where necessary |
| Face-verification raw frames | Do not retain by default; capture and process through approved provider/device flow where feasible |
| Biometric template/reference | Prefer provider-managed segregated storage; application stores only a protected provider reference. Any local template requires explicit approval, encryption, strict access, expiry and deletion on withdrawal |
| Consent and verification audit | Retain minimal consent version, purpose, timestamps, outcome and provider reference for the legally approved audit period; never retain raw biometric samples in audit logs |
| Mission telemetry | Retain for operational/safety period agreed with client and regulator |
| Delivery proof | Retain per contract and legal requirements with restricted access |
| Security/audit events | Tamper-evident retention per policy and applicable law |
| Incident evidence | Legal/safety hold until reviewed and formally released |

Exact periods must be confirmed before production.

## Data subject and breach process

Document privacy notice, access/correction/deletion handling, consent withdrawal, processor/vendor list, breach notification obligations and regional data residency. Cross-border media or biometric-data transfer is disabled until approved.
