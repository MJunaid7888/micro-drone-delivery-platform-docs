# Security Threat Model

## Assets

Aircraft command channel, operator identities, recipient tokens, mission plans, geofences, telemetry, camera/media data, cargo custody, vendor credentials, audit records and production configuration.

## Threats and controls

| Threat | Controls |
|---|---|
| Account takeover | MFA, phishing-resistant authentication where possible, session revocation, rate limits |
| Privilege escalation | RBAC, server-side authorization, separation of duties, privileged-action audit |
| Forged/replayed aircraft command | Vendor-supported auth, signed/nonce-bound requests where available, idempotency and acknowledgement correlation |
| Stale or spoofed telemetry | Source authentication, timestamp/freshness checks, sequence numbers where supported, anomaly state and vendor reconciliation |
| Recipient token theft/replay | Single-use hash, short expiry, order/site binding, attempt throttling |
| Payload compartment tampering | Hardware tamper signal where supported, event alert, incident hold and custody audit |
| Geofence/config tampering | Versioning, dual approval, change diff, staged simulation and signed release |
| Malicious media/upload | File type validation, malware scanning, isolated object storage, no execution of imported content |
| API abuse | Rate limiting, schema validation, WAF, least privilege and monitoring |
| Secrets leakage | Managed secret store, rotation, masked logs, no secrets in Git |
| Supply-chain compromise | Dependency scanning, pinned releases, signed artifacts, vendor firmware update procedure |
| Prompt injection in imported text/media metadata | Treat content as untrusted data; AI component cannot issue flight commands or change policy |

## Command security rules

- No public or browser endpoint accepts arbitrary raw aircraft command strings.
- Command types are allowlisted and mapped to vendor adapter methods.
- Every operation includes actor, role, mission, aircraft, reason, approval, idempotency key and correlation ID.
- An unknown acknowledgement cannot be interpreted as success.
- Emergency actions are documented, role-limited and tested; they are not a general bypass.

## Operational security

Restrict access to the aircraft and handover site. Protect controller devices, pairing credentials and maintenance ports. Keep production and simulation networks/credentials separate. Review access logs, rotate vendor credentials and conduct incident exercises before pilot.

## Customer face-verification threats

| Threat | Impact | Mitigation |
|---|---|---|
| Biometric template/reference disclosure | Irreversible privacy harm and account impersonation risk | Do not store raw images/templates in application by default; use an approved provider, encrypted segregated references, least privilege, access audit and deletion controls |
| Customer account takeover before enrollment/order binding | Attacker could bind their face to another person's account/order | Verify account control, require separate approved identity proofing when legal identity is required, MFA/risk checks for enrollment changes, notify customer of enrollment and recipient changes |
| Spoofed recipient presentation | Unauthorized parcel access | Use provider-supported liveness/presentation-attack checks, require landed-safe and cargo interlocks, rate-limit attempts, retain OTP/QR fallback and review suspicious attempts |
| Consent bypass or reuse for another purpose | Unlawful or unexpected processing | Versioned explicit consent, delivery-specific purpose binding, withdrawal workflow and no default enrollment |
| Feature repurposed for surveillance | Privacy and safety harm | No crowd/gallery search, watchlists, unknown-person identity search, in-flight biometric processing or persistent tracking; regression tests enforce scope |


Detailed customer face enrollment, verification, API, privacy and acceptance requirements: see `RECIPIENT-FACE-VERIFICATION-SPEC.md`.
