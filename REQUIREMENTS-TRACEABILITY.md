# Requirements Traceability Matrix

## Video-to-product traceability

| Source observation / client concept | Classification | Product requirement | Document | Test / acceptance |
|---|---|---|---|---|
| Micro-drone / miniature quadcopter shown in hand | VIDEO-OBSERVED | Select a supported commercial micro-UAS; physical limits from vendor only | PRD, TRD, M02 | Aircraft integration and vendor capability review |
| "Wide Field Cameras" | VIDEO-OBSERVED | Wide-field visual observation for flight context, designated-site inspection and operator awareness | SENSOR-AND-PERCEPTION-SPEC | Camera access, privacy-zone and feed tests |
| "Tactical Sensors" / sensor-based capabilities | VIDEO-OBSERVED | Auxiliary civilian situational-awareness sensors supported by the chosen aircraft | SENSOR-AND-PERCEPTION-SPEC | Sensor fault/freshness and obstacle-awareness tests |
| "Face Recognition" / biometric identification | VIDEO-OBSERVED | Supported customer face-verification capability: explicit-consent enrollment and one-to-one verification of the actual customer already bound to the order at a stationary landed handover station; OTP/QR alternative | SENSOR-AND-PERCEPTION-SPEC, PRIVACY-DATA-GOVERNANCE, M06 | Customer-account binding, consent, liveness, one-to-one match, no crowd/watchlist search, deletion, false-match rejection and fallback tests |
| "Payload" / attachable box concept | VIDEO-OBSERVED / client intent | Secure modular attachable cargo box for approved benign civilian items | PAYLOAD-DELIVERY-SPEC | Cargo eligibility, custody and landed-only handover tests |
| "AI" / automated identification and targeting area and land | VIDEO-OBSERVED / client intent | AI-assisted identification and assessment of the pre-approved delivery/landing area, with advisory landing support | SENSOR-AND-PERCEPTION-SPEC, M05 | Approved-zone matching, obstruction, confidence and operator-approval tests |
| "Shaped Explosive" label | VIDEO-OBSERVED; prohibited | Not implemented; cargo box is only for benign civilian deliveries | PAYLOAD-DELIVERY-SPEC, SAFETY-CASE | Prohibited-item and security review |
| Human-head / brain illustrations | VIDEO-OBSERVED; excluded | No human-targeting, harm, crowd biometrics or persistent person tracking | PRODUCT-SCOPE, SAFETY-CASE | Static scan and product review |
| No UI or operating workflow shown | VIDEO LIMITATION | Design operator console and delivery lifecycle as new product requirements | UX-UI-SPEC, PRD | UI workflow acceptance |
| No physical performance specifications shown | VIDEO LIMITATION | Leave mass, range, endurance, wind limits and envelope as vendor-validated TBD | PRODUCT-SCOPE | No undocumented hard-coded values |

## PRD requirement to test mapping

| Requirement IDs | Primary validation |
|---|---|
| FR-001–004 | Authentication, MFA, RBAC, audit and session tests |
| FR-010–014 | Aircraft registry, health/freshness and maintenance gating tests |
| FR-020–025 | Order, cargo allowlist, unknown-cargo rejection and envelope checks; M04-07 validates attachable box compatibility/status |
| FR-030–037 | Geofence, operator approval, command acknowledgement and no-airdrop checks |
| FR-040–046 | Wide-field camera/sensor status, landing-area assessment, consented one-to-one face verification, privacy boundaries and manual fallback tests |
| FR-050–055 | OTP/QR expiry/replay, customer-bound one-to-one face verification, consent/liveness, landed interlock and custody proof tests |
| FR-060–063 | Notification, historical timeline and provenance tests |
| FR-070–073 | Integration health and simulation/production isolation tests |

## Evidence labels

`VIDEO-OBSERVED` means directly visible; `PRODUCT-DESIGN` means introduced for civilian delivery; `ASSUMPTION` requires client confirmation; `TBD` is not to be guessed; `RELEASE-GATE` must pass before real operations.
