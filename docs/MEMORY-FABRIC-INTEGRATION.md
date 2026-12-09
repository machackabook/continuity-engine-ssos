# continuity-engine-ssos ↔ GAIA Memory Fabric

Status: federation contract staged on `feat/gaia-memory-fabric-federation-v2-20261209`.

## Project role

Sovereign operating-system continuity runtime.

## Shared contract

Use `GAIA_MEMORY_EVENT_V1` from `machackabook/NEXUS-SENTINEL-LEDGER`. Emit only `runtime.status` and `system.boot.receipt`; consume only approved knowledge cards and verification receipts.

## Safety

- Local-first; cross-repository transport disabled until authenticated endpoint and scoped credentials are configured outside Git.
- No raw chat ingestion, secrets, credentials, cookies, private keys or unnecessary personal data.
- Runtime telemetry is evidence, not permission to execute commands or change system state.
- Preserve boot, recovery and privilege boundaries. ADAM promotion remains Observe → Propose → Validate → Promote.
- Record source revision, digest, validation result and operator approval for promoted artifacts.
