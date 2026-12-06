# Deployment and Operations

## Environments

- `local`: developer workstations; simulator only.
- `staging`: test vendor sandbox and simulated aircraft identities; cannot reach production aircraft.
- `production`: approved sites/accounts/aircraft only; live commands disabled by default until release sign-off.

## Deployment baseline

- Containerize backend and workers.
- Use managed PostgreSQL and Redis with private networking.
- Use encrypted object storage for restricted evidence.
- Use TLS, managed secrets, database backups and infrastructure-as-code.
- Configure centralized logs, metrics, traces, queue health, vendor-adapter health and alert delivery.
- Use blue/green or controlled rolling release for API; no release during active operations without operations approval.

## Production enablement checklist

- Signed PRD/TRD and client scope.
- Aircraft/vendor integration approved and documented.
- Jurisdiction and site permissions recorded.
- Safety case and operating procedures signed.
- Operator and maintenance training verified.
- Cargo allowlist and compartment interlock validated.
- Backup restore tested; incident and lost-link drills completed.
- Security review, dependency scan and secret scan passed.
- Production aircraft allowlist explicitly configured.
- Live-flight feature flag approved by designated release authorities.

## Runbooks

- Stale telemetry: mark aircraft state uncertain, alert operator, do not infer safe status, follow aircraft procedure.
- Vendor adapter down: block new dispatch; active aircraft follows aircraft-native behavior and local operator procedure.
- Recipient handover failure: keep bay locked, offer approved retry or return/secure process.
- Security event: revoke credentials, isolate affected API/adapter, preserve logs and initiate incident response.
- Database/object store outage: stop new dispatches; preserve aircraft safety autonomy; restore and reconcile from vendor source.

## Backups and recovery

Back up database and evidence metadata; test restore regularly. Object storage should have versioning/retention lock where appropriate. Maintain a recovery procedure to reconcile active mission state with the aircraft/vendor source before re-enabling dispatch.
