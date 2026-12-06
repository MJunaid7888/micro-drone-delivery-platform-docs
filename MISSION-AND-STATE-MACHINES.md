# Mission and State Machines

## Delivery order states

`DRAFT → SUBMITTED → SCREENING → ACCEPTED → READY_FOR_DISPATCH → ASSIGNED → IN_PROGRESS → DELIVERED`

Alternative terminal/exception states: `REJECTED`, `CANCELLED`, `FAILED`, `RETURNED`, `EXCEPTION_REVIEW`.

## Mission states

`PLANNED → PREFLIGHT_REVIEW → APPROVED → LAUNCH_REQUESTED → ACTIVE → DELIVERY_AREA_IDENTIFIED → LANDING_AREA_ASSESSED → APPROACHING_SITE → LANDING_REPORTED → LANDED_SAFE → HANDOVER_PENDING → RECIPIENT_VERIFICATION_PENDING → RECIPIENT_VERIFIED → HANDOVER_AUTHORIZED → COMPLETE`

Exception states: `BLOCKED`, `HOLD`, `VERIFICATION_FALLBACK_REQUIRED`, `RETURN_REQUESTED`, `RETURNING`, `ABORT_REQUESTED`, `ABORTED`, `LINK_LOSS`, `STATE_UNKNOWN`, `EMERGENCY`, `CLOSED_WITH_INCIDENT`.

Rules:
- State transitions are server-side and validated against allowed transition graph.
- Operator approval is a distinct record from mission status.
- `ACTIVE` cannot be inferred from a stale location update.
- `DELIVERY_AREA_IDENTIFIED` and `LANDING_AREA_ASSESSED` are advisory perception milestones tied to a pre-approved zone; they do not authorize landing.
- The operator and manufacturer-supported flight controller retain authority for the approach and landing workflow.
- `LANDED_SAFE` requires fresh vendor/aircraft evidence; a map pin alone is insufficient.
- Face verification can start only from `HANDOVER_PENDING` after landed-safe/site/safe-motor checks; it is bound to the enrolled customer and current order.
- Failed, declined, inconclusive or unavailable face verification transitions to `VERIFICATION_FALLBACK_REQUIRED`; OTP/QR or the documented human-assisted alternative remains available.
- `RECIPIENT_VERIFIED` requires a valid single-use result (face 1:1 + required liveness, or OTP/QR). `HANDOVER_AUTHORIZED` additionally requires cargo/compartment and operator-policy checks; neither state is a flight-control command.
- On `STATE_UNKNOWN`, do not issue contradictory commands or unlock cargo. Reconcile against the aircraft/vendor source and require operator review.

## Aircraft states

`UNREGISTERED`, `AVAILABLE`, `INSPECTION_DUE`, `READY`, `ASSIGNED`, `IN_MISSION`, `GROUNDED`, `MAINTENANCE`, `FAULT`, `OFFLINE`, `UNKNOWN`.

## Payload custody states

`DECLARED`, `SCREENING`, `ACCEPTED`, `LOADED`, `SEALED`, `IN_TRANSIT`, `LANDED`, `HANDOVER_AUTHORIZED`, `RETRIEVED`, `DELIVERED`, `REJECTED`, `TAMPER_HOLD`, `RETURN_REQUIRED`, `INCIDENT_HOLD`.

## Idempotency and event ordering

Every transition carries an idempotency key, aggregate version and correlation ID. Duplicate vendor events must not duplicate transitions. Late telemetry cannot regress a terminal state. Conflicting authoritative events create an exception for reconciliation rather than silently selecting one.
