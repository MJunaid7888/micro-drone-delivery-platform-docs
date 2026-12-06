# Micro-Drone Delivery Platform — Documentation

**Repository type:** Documentation-only product specification  
**Product direction:** Non-weaponized micro-UAS delivery platform  
**Source material:** User-provided 47.06-second vertical video, “AI's Darkest Warning — The rise of micro-drones.”  
**Status:** Product baseline draft; hardware, jurisdiction, operating envelope, payload limits and vendors require client confirmation.

## Product summary

This project translates the small quadcopter concept shown in the reference video into a **civilian delivery system**. The platform manages delivery requests, validates cargo eligibility, plans and supervises missions, monitors an approved aircraft, verifies a recipient at a designated delivery point, and records proof of handover.

The platform is a supervised civilian micro-drone delivery system. It preserves the reference concept's miniature quadcopter, wide-field visual observation, auxiliary/tactical-labelled sensors, AI-assisted area recognition and landing, and attachable box-style payload concept. The payload is a secure module for benign cargo such as documents, approved medicines and small parcels. The baseline delivery method is **identify the approved delivery/landing area, approach under the approved flight system, land, secure, authenticate, open the box and hand over the cargo**. Customer face verification is a supported core capability: the actual customer may opt in to enrollment and complete an order-bound, one-to-one face check with liveness at the landed handover station; OTP/QR remains an equivalent alternative. No human targeting, crowd identification, watchlists, covert surveillance, weapons, explosives, harmful cargo or mid-air cargo release is in scope.

## Documentation map

| Path | Purpose |
|---|---|
| `VIDEO-SOURCE-ANALYSIS.md` | What the video visibly supports, limitations and timestamped evidence notes |
| `MASTER-PRD.md` | Product scope, users, user journeys, functional and non-functional requirements |
| `MASTER-TRD.md` | Target technical design, system components, data, integrations and release gates |
| `ARCHITECTURE.md` | Logical architecture and component responsibilities |
| `PRODUCT-SCOPE-AND-ASSUMPTIONS.md` | Boundaries, assumptions, decisions and unresolved questions |
| `REQUIREMENTS-TRACEABILITY.md` | Video-to-product adaptation and requirement-to-test traceability |
| `PAYLOAD-DELIVERY-SPEC.md` | Safe cargo eligibility, custody and landed handover requirements |
| `SENSOR-AND-PERCEPTION-SPEC.md` | Wide-field cameras, situational-awareness sensors, safe landing perception and customer-bound recipient verification |
| `RECIPIENT-FACE-VERIFICATION-SPEC.md` | Full customer enrollment, explicit consent, one-to-one face verification, liveness, API/data, privacy, fallback and acceptance requirements |
| `MISSION-AND-STATE-MACHINES.md` | Mission, aircraft, delivery and exception states |
| `DOMAIN-MODEL.md` / `DATA-DICTIONARY.md` | Entity model and principal data fields |
| `API-CONTRACTS.md` | Proposed application API and event contracts |
| `UX-UI-SPEC.md` | Screens, roles, interaction states and user-visible information |
| `SAFETY-CASE.md` | Hazard analysis, mitigations and flight-operation safety gates |
| `SECURITY-THREAT-MODEL.md` | Cybersecurity, command integrity and physical security threats |
| `PRIVACY-DATA-GOVERNANCE.md` | Camera privacy, retention, access and data minimization |
| `AIRSPACE-AND-REGULATORY-CHECKLIST.md` | Jurisdiction-dependent approvals and operating constraints |
| `TEST-AND-VALIDATION.md` | Simulation, bench, controlled-site and release test strategy |
| `DEPLOYMENT-AND-OPS.md` | Environments, observability, runbooks and release controls |
| `MAINTENANCE.md` / `INCIDENT-RESPONSE.md` | Aircraft readiness, service and incident handling |
| `BUILD-WORKFLOW.md` / `BOOTSTRAP.md` | Development sequence and repository setup |
| `PRDs/` | One product requirements document for each milestone M01–M09 |
| `TR/` | One technical requirements document for each milestone M01–M09 |
| `.agents/` | AI-coding-agent reading order and implementation rules |

## Recommended implementation sequence

M01 discovery/compliance/hardware selection → M02 aircraft integration and telemetry → M03 camera/sensor perception, AI delivery-area identification and recipient verification → M04 cargo compartment and custody → M05 mission planning/geofencing and AI-assisted approved landing-area assessment → M06 order and recipient delivery workflow → M07 operations intelligence/alerts → M08 safety/security validation → M09 controlled pilot and production operations.

Do not skip milestones or enable real flights merely because software tests pass. Each flight-related milestone has simulation and controlled-site gates. Real-world operations require aircraft-manufacturer limits, qualified operators, local permissions and a signed safety case.

## Open client decisions

1. Country/countries and operating jurisdiction.
2. First use case and delivery site (private campus, industrial site, medical campus, etc.).
3. Aircraft manufacturer/model and supported developer interface.
4. Payload classes, maximum mass/volume and proof-of-handover process.
5. Whether operations are visual-line-of-sight (VLOS) only in the first pilot (recommended).
6. Connectivity, maps, weather and identity/notification vendors.
7. Required languages, hosting region, retention and user roles.

## Non-negotiable safety boundary

- Civilian, non-hazardous cargo only; prohibited-item policy enforced at booking and loading.
- No weapon, explosive, harmful chemical, incendiary, covert surveillance or human-targeting feature.
- Customer face verification is supported as a core capability, but each customer must explicitly opt in; it verifies only the enrolled customer already bound to the order using 1:1 matching and liveness at a landed handover station. OTP/QR remains an equivalent alternative. No crowd scanning, watchlists, remote biometric surveillance, persistent identity tracking or person-targeting.
- No mid-air cargo release or airdrop. Cargo remains secured until the aircraft is on an approved landing surface, motor/flight state is safe, and an authorized handover has been completed.
- No autonomous operation outside approved geofences, airspace, weather and aircraft limits. Human operator oversight and an independent abort/return/land procedure are required.
- Do not bypass manufacturer safety interlocks or local aviation requirements.

## Source truth and uncertainty

The reference clip is a short concept/warning presentation, not a product specification or working software demo. Only the content explicitly recorded in `VIDEO-SOURCE-ANALYSIS.md` is attributed to the video. All added delivery workflows, architecture and operating rules are product-design recommendations and are labelled as such. Unknown physical specifications remain `TBD` until a specific aircraft and payload are selected.
