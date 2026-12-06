# Data Dictionary (Initial)

| Entity | Key fields | Notes |
|---|---|---|
| `users` | id, email, status, mfa_state, created_at | No shared accounts |
| `roles` / `user_roles` | role_key, user_id | RBAC |
| `sites` | id, name, timezone, address_ref, status | Site permissions stored separately |
| `geofences` | id, site_id, geometry, version, valid_from, valid_to | Approved operational boundary |
| `landing_zones` | id, site_id, marker_ref, safe_state_policy | Only designated handover zones |
| `aircraft` | id, vendor, model, serial_ref, adapter_id, status | Avoid exposing serial unnecessarily |
| `aircraft_capabilities` | aircraft_id, version, source_ref, payload_limit_ref, operating_limits_ref | Vendor-sourced, versioned |
| `inspections` | aircraft_id, checklist_version, result, operator_id, performed_at | Failed inspection grounds aircraft |
| `maintenance_records` | aircraft_id, defect, action, technician_id, closed_at | Service history |
| `delivery_orders` | id, pickup_site_id, drop_site_id, recipient_id, status, window | Delivery lifecycle |
| `cargo_items` | order_id, category, declared_mass, dimensions, screening_state | Restricted cargo fields |
| `compartments` | aircraft_id, compartment_ref, lock_state, door_state, tamper_state | Hardware-dependent states |
| `recipient_tokens` | order_id, token_hash, expires_at, consumed_at, site_id | Single-use QR/OTP only |
| `recipient_biometric_consents` | recipient_id, consent_version, notice_version, purpose, granted_at, withdrawn_at, status, policy_ref | Explicit, granular and revocable; no preselected consent; OTP/QR alternative remains available |
| `recipient_face_enrollments` | recipient_id, provider_key, protected_subject_ref, status, consent_ref, created_at, expires_at, deletion_state | Customer-bound enrollment; provider-managed reference only; no raw image/template in general DB |
| `recipient_face_verification_attempts` | order_id, recipient_id, site_id, station_id, provider_ref, challenge_ref, outcome, liveness_outcome, attempted_at, expires_at, consent_ref | 1:1 order-bound customer verification; no raw image/template/vector/match score in general DB |
| `handover_authorization_grants` | order_id, recipient_id, site_id, method, verification_ref, expires_at, consumed_at, state | Short-lived single-use grant; never a substitute for landed-safe or compartment interlocks |
| `biometric_template_refs` | recipient_id, protected_provider_ref, created_at, expires_at, deletion_state | Prefer provider-managed biometric template storage; platform retains only protected reference; local template storage requires separate legal/security approval |
| `missions` | order_id, aircraft_id, operator_id, status, plan_version | One order may have multiple attempts/missions |
| `operator_approvals` | mission_id, user_id, approval_type, decision, approved_at | Separate explicit approvals |
| `telemetry_events` | aircraft_id, mission_id, source_time, received_at, payload, schema_version | Partition by time if needed |
| `perception_events` | mission_id, sensor_id, observation_type, confidence, observed_at, zone_ref | Advisory only; delivery-area/landing-zone assessment, never person targeting |
| `command_records` | mission_id, actor_id, command_type, request_id, ack_state, result | No arbitrary raw command endpoint |
| `custody_events` | cargo_id, event_type, actor, occurred_at, evidence_ref | Chain-of-custody |
| `delivery_proofs` | order_id, mission_id, proof_type, confirmed_at, recipient_ref | Minimize PII |
| `alerts` | severity, source, state, acknowledged_by | Alert acknowledgement audited |
| `incidents` | mission_id, category, severity, timeline_ref, status | Controlled access |
| `audit_events` | actor, action, resource, before_hash, after_hash, correlation_id | Append-only |

All timestamps are UTC. Local time is presentation-only and must be derived from site timezone. Retention and partitioning are configured by policy.
