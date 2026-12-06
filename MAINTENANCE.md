# Maintenance and Aircraft Readiness

## Aircraft lifecycle

`REGISTERED → INSPECTION_DUE → READY → ASSIGNED → IN_MISSION → POST_FLIGHT_CHECK → READY` with `GROUNDED` and `MAINTENANCE` hold states.

## Requirements

- Record manufacturer/model, serial reference, firmware version, capability profile, service history and responsible technician.
- Use manufacturer-prescribed inspection and battery handling procedures.
- Record preflight/postflight checklist outcome and defect evidence.
- Any unresolved critical defect grounds the aircraft.
- Firmware/configuration changes require approval, version capture and regression test.
- Battery condition, cycle count and storage status are recorded when supported by vendor telemetry/process.
- Compartment and sensor checks are included in the approved inspection checklist.
- Return-to-service requires authorized technician sign-off and updated audit event.

Exact service intervals and battery thresholds are vendor-specific and must not be invented in this document.
