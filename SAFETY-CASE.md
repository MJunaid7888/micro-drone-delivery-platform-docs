# Safety Case and Hazard Register

## Safety objective

Prevent injury, property damage, unauthorized flight, loss of cargo custody and unsafe access to the aircraft/payload compartment. This document is a software/product safety baseline, not a substitute for a formal aviation safety assessment by qualified specialists.

## Safety principles

- Manufacturer limits and native failsafes are authoritative.
- Unknown, stale or contradictory critical state fails closed.
- Human operator approval and supervision are required in the initial pilot.
- Flight tests begin in simulation, then controlled site with inert test cargo.
- Cargo stays secured until aircraft is landed and safe.
- No flight over people/crowds/public roads in baseline pilot; local rules and site risk assessment may impose stricter limits.

## Initial hazard register

| ID | Hazard | Potential consequence | Required controls |
|---|---|---|---|
| H-01 | Aircraft fault or loss of lift/propulsion | Crash, injury, property damage | Approved aircraft, preflight checks, maintenance, flight envelope and controlled-site operations |
| H-02 | Lost command/telemetry link | Operator unaware of aircraft state | Aircraft-native lost-link failsafe, stale-state UI, operator procedure, no cloud-only control |
| H-03 | Low battery / return margin | Unsafe landing or stranded aircraft | Vendor battery thresholds, readiness gate, return reserve from approved operating procedure |
| H-04 | Geofence/site configuration error | Entry into restricted/unsafe area | Versioned geofence, dual review, simulation replay, launch gate |
| H-05 | Weather outside approved limits | Loss of control or unsafe landing | Trusted weather source, freshness threshold, vendor limits, block on unknown conditions |
| H-06 | Obstacle/perception miss | Collision | Validated sensor set, operator supervision, safe landing sites, fallback procedures |
| H-07 | False obstacle/landing-zone detection | Mission diversion or unsafe action | Advisory-only AI, confidence/freshness, operator review |
| H-08 | Payload exceeds aircraft envelope | Stability or performance risk | Manufacturer limits, declared mass/size, loading verification, dispatch block |
| H-09 | Cargo bay opens in flight | Falling cargo / injury | Hardware and software interlock; require landed-safe state and authorized recipient |
| H-10 | Recipient token stolen/replayed | Unauthorized cargo access | Single-use, short-lived, site-bound token, rate limit and audit |
| H-11 | Software sends duplicate/conflicting command | Unexpected aircraft behavior | Idempotency, command state machine, acknowledgement and reconcile-on-unknown |
| H-12 | Cloud outage | Loss of dashboard/control visibility | Aircraft-native failsafe, local operator procedure, graceful degraded mode |
| H-13 | Unapproved or hazardous cargo | Harm or legal exposure | Allowlist, prohibited list, screening, manual review, sealed-custody record |
| H-14 | Privacy breach from camera footage | Personal data exposure | Data minimization, consented one-to-one handover-only face verification, no crowd/watchlist search, access control, short retention and privacy zones |

## Safety gates for launch

A launch request is blocked unless all configured gates are `PASS`: aircraft registered/approved; current health; inspection passed; battery/mission capability accepted by vendor profile; correct operator assigned; site/geofence/airspace permission confirmed; weather within approved limits; cargo eligible and within manufacturer envelope; telemetry/adapter healthy; mission plan version approved; emergency procedure available.

## Delivery handover safety gates

The bay remains locked unless aircraft is confirmed landed in the approved zone, safe state is confirmed by authoritative vendor/hardware evidence, recipient token is valid, handover authorization exists, and there is no tamper/incident hold. Any unknown state denies access.

## Required evidence

- Hazard review and sign-off.
- Aircraft vendor manuals and approved operating envelope.
- Site survey and geofence review.
- Operator competency/training record.
- Simulation and controlled-site test reports.
- Lost-link, low-battery, sensor-failure and failed-handover drills.
- Incident-response exercise and safety-case approval.

## Residual risk

Residual risk cannot be declared acceptable in this generic document. It must be reviewed by the client, aircraft manufacturer/authorized integrator, qualified remote pilot and relevant aviation/safety authority for the chosen operation.
