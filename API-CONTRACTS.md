# API Contracts (Proposed v1)

Base path: `/api/v1`. All endpoints require authentication except explicitly public, short-lived recipient handover endpoints. OpenAPI 3.1 is the source of truth.

## Main resources

| Method | Endpoint | Purpose |
|---|---|---|
| GET/POST | `/aircraft` | List/register approved aircraft |
| GET/PATCH | `/aircraft/{id}` | Aircraft profile and status |
| POST | `/aircraft/{id}/inspections` | Record readiness checklist |
| GET/POST | `/sites` | Manage operating sites |
| GET/POST | `/geofences` | Versioned operating boundaries |
| GET/POST | `/delivery-orders` | Create and list orders |
| GET/PATCH | `/delivery-orders/{id}` | Order details/status |
| POST | `/delivery-orders/{id}/screen` | Run cargo eligibility policy |
| POST | `/delivery-orders/{id}/assign` | Assign aircraft/operator |
| POST | `/missions` | Create mission draft |
| POST | `/missions/{id}/approve` | Explicit operator approval |
| POST | `/missions/{id}/launch-request` | Request vendor mission start after gates |
| POST | `/missions/{id}/safe-action` | Request supported hold/return/land/abort action |
| GET | `/missions/{id}/timeline` | Mission/audit timeline |
| POST | `/delivery-orders/{id}/recipient-token` | Issue short-lived single-use handover token |
| POST | `/handover/verify` | Validate QR/OTP or consented one-to-one recipient verification and landed-state interlocks |
| POST | `/recipients/{recipientId}/face-enrollment/sessions` | Start consented customer face enrollment through approved provider/SDK |
| GET | `/recipients/{recipientId}/face-enrollment` | Read non-sensitive enrollment status |
| DELETE | `/recipients/{recipientId}/face-enrollment` | Withdraw enrollment and request biometric-reference deletion |
| POST | `/recipients/{recipientId}/face-consents` | Create or withdraw versioned explicit consent |
| POST | `/handover/face-verification/attempts` | Verify the actual enrolled customer 1:1 for a specific order/site after landed-safe checks |
| GET | `/handover/face-verification/attempts/{attemptId}` | Read normalized verification outcome without biometric material |
| POST | `/handover/face-verification/provider-callback` | Receive authenticated, replay-protected provider result |
| POST | `/handover/{id}/confirm` | Record cargo retrieval |
| GET | `/alerts` | List operational alerts |
| POST | `/incidents` | Create incident record |
| GET | `/integrations/health` | Provider/adapter health |

## Standard request metadata

- `Idempotency-Key` for non-idempotent create/command operations.
- `X-Correlation-ID` for cross-service tracing.
- `If-Match` / version field for concurrent state updates.
- UTC timestamp values in ISO 8601.

## Error envelope

```json
{
  "error": {
    "code": "SAFETY_GATE_BLOCKED",
    "message": "Mission cannot proceed because a required safety gate is not satisfied.",
    "correlationId": "uuid",
    "details": [{"gate": "AIRCRAFT_STATUS_FRESH", "state": "UNKNOWN"}]
  }
}
```

Do not expose secrets, raw recipient tokens, sensitive telemetry or internal command credentials in errors.

## Mission command rules

- The UI cannot send raw aircraft commands.
- Every mission command is checked by RBAC, policy engine, aircraft state, approved action allowlist and operator approval.
- Command submission returns `PENDING_ACK`; final state comes from a correlated vendor acknowledgement/event.
- Timeouts become `ACK_UNKNOWN`, not automatic success. Reconcile with vendor before retrying.
- Duplicate requests with the same idempotency key return the original operation result.

## Recipient handover rules

Customer face verification is a supported delivery capability, but each customer must explicitly opt in and OTP/QR remains an equivalent alternative. Enrollment is bound to the customer account; any legal-identity claim requires separate approved identity proofing. A live sample is compared 1:1 only against the recipient already bound to the specific order. The attempt must be order-, recipient-, site-, station-, consent- and time-bound, single-use and available only after verified landed-safe evidence. Use provider-supported liveness checks and signed/replay-protected callbacks. No watchlist/gallery/crowd search is permitted. A match alone never unlocks cargo: backend policy must also validate landed-safe evidence, cargo/compartment interlocks and required operator authorization. Rate-limit failures and record minimal audit references without storing raw face images, biometric templates or plaintext tokens.

## Realtime events

WebSocket event names include `aircraft.telemetry.updated`, `mission.state.changed`, `mission.alert.raised`, `cargo.custody.changed`, `handover.state.changed`, `integration.health.changed` and `incident.opened`. Every event has `eventId`, `schemaVersion`, `occurredAt`, `receivedAt`, `source`, `correlationId` and `payload`.


Detailed customer face enrollment, verification, API, privacy and acceptance requirements: see `RECIPIENT-FACE-VERIFICATION-SPEC.md`.
