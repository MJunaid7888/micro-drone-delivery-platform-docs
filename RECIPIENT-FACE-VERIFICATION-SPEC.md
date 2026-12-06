# Recipient Face Verification Specification

**Status:** Required platform capability; recipient participation is opt-in and OTP/QR remains an equivalent alternative.  
**Purpose:** Verify that the person collecting a delivery is the enrolled customer/recipient bound to that specific order.

## 1. Definitions and distinction

- **Face enrollment:** The customer deliberately registers a face-verification credential through an approved enrollment flow and gives explicit, informed consent.
- **Face verification (1:1):** A live face sample from the recipient is compared only with the enrolled reference already bound to that customer's account and delivery order.
- **Face recognition (1:N):** Searching a face against a gallery, crowd, watchlist or unknown-person collection. This is not part of this product.
- **Identity proofing:** A separate process that establishes the legal identity behind a customer account (for example, an approved identity provider or client-controlled in-person check). Face verification alone does not establish legal identity if the enrollment account was never identity-proofed.

The product MUST provide a customer face-verification capability for eligible deliveries. Each customer must actively opt in; a customer who declines, cannot complete, or fails face verification MUST be offered OTP/QR or an approved human-assisted alternative without penalty.

## 2. Customer identity binding and enrollment

1. Create or locate the customer account and verify control of its registered contact channel.
2. Where the client requires proof of a real-world legal identity, complete the separately approved identity-proofing/KYC process before marking the account `IDENTITY_VERIFIED`. Do not claim government/legal identity verification if only email/phone account ownership was checked.
3. Show a clear notice describing purpose, biometric processing, provider, data location where known, retention/deletion, withdrawal, and the OTP/QR alternative.
4. Obtain explicit affirmative consent. Consent must not be preselected, bundled into unrelated terms, or treated as compulsory to receive a delivery.
5. Run enrollment through an approved provider-hosted or protected device SDK flow. Capture only what is necessary for enrollment and any provider-supported liveness/presentation-attack checks.
6. Store a protected provider subject/reference and consent record, not a raw face image or reusable template in ordinary application tables. Do not copy provider biometric material into telemetry, logs, analytics or general file storage.
7. Bind the enrolled recipient reference to the customer account. At order creation, bind the order to exactly one intended recipient account and the current verification policy version.
8. Allow the customer to view enrollment status, withdraw consent, request deletion and choose OTP/QR instead.

Enrollment statuses: `NOT_ENROLLED`, `CONSENT_REQUIRED`, `PENDING_PROVIDER`, `ENROLLED`, `SUSPENDED`, `WITHDRAWN`, `EXPIRED`, `DELETION_PENDING`, `DELETED`, `FAILED`.

## 3. Delivery-time verification workflow

1. The delivery order must already contain the intended `recipient_id`; the recipient must sign in to the customer handover experience or use a delivery-bound station challenge.
2. Face verification may begin only after the aircraft reports an authoritative `LANDED_SAFE` state at the order's approved handover site, with the required stationary/safe-motor and compartment interlocks independently confirmed.
3. The customer explicitly selects face verification and sees a just-in-time notice. The customer uses their own authenticated app or a stationary ground handover terminal. The aircraft's in-flight wide-field camera stream is not used as a biometric capture source.
4. The backend creates a cryptographically random, short-lived, single-use challenge bound to `order_id`, `recipient_id`, `handover_site_id`, station/session and consent version.
5. The approved provider performs a live 1:1 comparison only against the enrolled reference for that recipient, plus provider-supported liveness/presentation-attack checks. No gallery search or person discovery is permitted.
6. The provider returns a signed/correlated result: `MATCH`, `NO_MATCH`, `INCONCLUSIVE`, `LIVENESS_FAILED`, `UNAVAILABLE` or `ERROR`. Do not expose raw images, templates or detailed match scores to operators.
7. A `MATCH` plus successful required liveness checks creates a short-lived, single-use `RECIPIENT_VERIFIED` grant. This grant is not a physical unlock command.
8. The payload service separately re-checks landed-safe evidence, order/site binding, cargo custody, tamper state, compartment state, operator policy and grant expiry before authorizing handover.
9. The recipient retrieves the parcel and confirms receipt. Record the verification method and minimal provider result reference in the delivery audit trail.
10. If the result is non-match, inconclusive, provider unavailable, liveness failure, or timeout, fail closed for the biometric method and offer OTP/QR or the documented human-assisted exception flow.

## 4. Handover authorization policy

A face-match result alone MUST NOT unlock a cargo compartment. Handover authorization requires all configured predicates to pass:

- Valid, non-cancelled delivery order and recipient binding
- Recipient verification result is valid, unexpired, single-use and order/site-bound
- If face verification is used: active consent, enrolled recipient reference, provider `MATCH`, required liveness result passed, and no revocation/expiry
- Authoritative aircraft `LANDED_SAFE` evidence and safe-motor/interlock state
- Correct handover site and approved compartment/cargo custody state
- No tamper, incident hold, policy block or conflicting state
- Required operator/role authorization under the client operating procedure

The backend, not the client app or provider callback, evaluates the complete policy. Every decision is audited.

## 5. Privacy, consent and biometric-data controls

- Explicit, informed, granular and revocable consent is required for enrollment and any verification processing.
- Provide a non-biometric alternative with comparable service access. Face verification must not be the sole route to receiving a parcel.
- Purpose is limited to verifying the recipient for the specific delivery service. No advertising, emotion inference, demographic inference, employee monitoring, surveillance or unrelated analytics.
- One-to-one matching only. No crowd scanning, watchlists, unknown-person identification, persistent identity tracking or in-flight biometric processing.
- Prefer a provider that stores protected biometric templates in its segregated environment and returns signed result references. The platform stores no raw face media by default.
- If any biometric reference must be stored by the platform, encrypt it with managed keys, isolate access, audit all reads/exports, define expiry and deletion, and complete jurisdictional/privacy review first.
- Do not log face images, templates, biometric vectors, raw provider tokens, match scores, full identity documents or raw challenge secrets.
- Consent withdrawal immediately disables future face-verification attempts and starts the documented provider deletion workflow where applicable. Previously created delivery/audit records retain only the minimum lawful proof that a verification event occurred, not the biometric itself.
- Retention, residency, cross-border processing, processor contracts and breach obligations must be approved for the operating jurisdiction before production.

## 6. API and integration contract

Recommended endpoints under `/api/v1`:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/recipients/{recipientId}/face-enrollment/sessions` | Start provider-hosted/device-SDK enrollment after identity and consent gates |
| GET | `/recipients/{recipientId}/face-enrollment` | Read enrollment status and non-sensitive provider reference metadata |
| DELETE | `/recipients/{recipientId}/face-enrollment` | Withdraw enrollment and request provider deletion |
| POST | `/recipients/{recipientId}/face-consents` | Create or withdraw versioned consent record |
| POST | `/handover/face-verification/attempts` | Start order-bound 1:1 verification after landed-safe checks |
| GET | `/handover/face-verification/attempts/{attemptId}` | Read normalized outcome without biometric material |
| POST | `/handover/face-verification/provider-callback` | Receive authenticated, signature-verified provider result |

Provider callbacks must be authenticated, replay-protected, idempotent and correlated to the original challenge. Capture media should flow directly to the approved SDK/provider where feasible; do not relay or persist it through ordinary application logging/storage.

Normalized attempt fields: `attempt_id`, `order_id`, `recipient_id`, `handover_site_id`, `station_id`, `consent_ref`, `provider_ref`, `challenge_ref`, `outcome`, `liveness_outcome`, `attempted_at`, `expires_at`, `correlation_id`, `policy_version`.

Never store raw face samples, biometric templates/vectors or provider secrets in this record.

## 7. UI requirements

### Customer account / enrollment
- Face verification enrollment status and clear opt-in explanation
- Identity/account verification status, with distinction between contact verification and legal identity proofing
- Consent version, date, provider and purpose summary
- Enroll, withdraw, delete request and choose OTP/QR controls

### Delivery handover
- Order and delivery point confirmation
- Clear landed-safe status from the platform; do not ask the customer to approach an unsafe aircraft
- Choice of face verification or OTP/QR
- Provider-hosted live capture/liveness instructions with accessibility guidance
- Neutral states for checking, match, non-match, inconclusive, liveness failure and provider unavailable
- OTP/QR fallback and customer-support route
- Success screen only after the backend authorizes handover; never display “box unlocked” from a face match alone

### Operator console
- Show only `VERIFIED`, `NOT_VERIFIED`, `ALTERNATIVE_REQUIRED` or `PENDING`, plus timestamp and minimal audit reference
- Do not expose customer face images, templates, biometric vectors or match scores
- Do not provide operator controls to override a failed face check; use the documented alternate verification process

## 8. Security and abuse controls

- Short-lived single-use challenge; bind to order, recipient, site and handover session.
- Rate-limit attempts and apply risk-based cooldown without locking a customer out of OTP/QR.
- Reject stale, replayed, mismatched-recipient, mismatched-order, wrong-site or revoked-consent callbacks.
- Verify provider signatures and issuer/audience claims; protect callback secrets in managed secret storage.
- Use liveness/presentation-attack detection from the selected provider; do not invent an accuracy threshold before evaluation.
- Alert on abnormal retries, provider mismatch, consent changes and suspected account takeover.
- Keep face verification independent from flight perception: it never steers, follows, selects or tracks a person or aircraft route.

## 9. Acceptance tests

- Correct enrolled recipient with active consent and provider match can obtain a valid, order-bound verification grant after landed-safe checks.
- A different person's face does not verify for the recipient account.
- Face verification does not claim legal identity unless the separate identity-proofing requirement passed.
- Face verification is blocked before landing, while airborne, at the wrong site, with stale/unknown safety state or with an unsafe compartment state.
- Non-match, inconclusive, liveness failure, provider error and timeout do not unlock cargo; OTP/QR fallback remains usable.
- Revoked/expired consent and deleted/expired enrollment are rejected.
- Replayed, expired or cross-order/provider callbacks are rejected.
- No crowd/gallery/watchlist/unknown-person search endpoint or function exists.
- Raw face media, templates, vectors and match scores do not appear in app DB, telemetry, logs, analytics or operator UI.
- Customer can withdraw consent and request deletion; provider deletion status is auditable.
- Service remains usable through OTP/QR when customer declines face verification or provider is unavailable.

## 10. Client decisions required before production

1. Operating jurisdiction and legal/privacy review for biometric processing.
2. Whether the client requires verified legal identity (KYC) or only account-holder verification.
3. Approved identity-proofing and face-verification provider, hosting region and processor terms.
4. Enrollment channel (customer mobile app, web SDK or staffed ground station).
5. Consent wording, retention schedule, deletion SLA and customer-support process.
6. Whether face verification is enabled by default as an available option for eligible customers; customer participation must always remain voluntary.
7. OTP/QR and manual exception policy for customers who cannot or do not wish to use biometrics.

Until these decisions are approved, implement the adapter contract and simulation tests only; production biometric enrollment remains disabled.
