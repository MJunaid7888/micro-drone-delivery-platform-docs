# Build Workflow

## Repository rule

This is a documentation-only repository. Product code should live in separate application repositories selected by the client. Never commit `.env`, secrets, customer records, recipient data, raw location traces or restricted media.

## Development loop

1. Read `AGENTS.md`, `CONTRACTS.md`, `ARCHITECTURE.md` and the active milestone PRD/TR.
2. Confirm acceptance criteria and dependencies.
3. Implement a thin vertical slice behind feature flags.
4. Add unit, contract, integration and negative tests.
5. Review security, privacy and safety impact.
6. Update OpenAPI, data dictionary, ADRs and operational docs.
7. Run CI and produce a milestone handoff report.
8. Do not proceed until the milestone gate passes.

## Milestones

M01 Discovery / site / jurisdiction / aircraft selection  
M02 Aircraft adapter / simulator / telemetry  
M03 Cameras, sensors, AI area identification and recipient verification  
M04 Secure cargo bay and custody  
M05 Mission planner and geofence policy  
M06 Delivery order, recipient and handover  
M07 Operations dashboard, alerting and evidence  
M08 Safety/security validation  
M09 Controlled pilot and production operations

## Branch and commit conventions

- Branch: `feat/Mxx-short-description`, `fix/...`, `docs/...`.
- Commit: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
- Pull request must link requirement IDs and tests.
- Changes to safety gates, payload policy, command allowlist or geofence require safety/security review.
