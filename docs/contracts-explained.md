# Contracts

## What a contract is

A contract is a JSON Schema file that defines the exact structure
of a communication between two agents. It's not documentation.
It's enforced at runtime — ARI validates every inbound payload
against the relevant contract schema before routing it.

If the payload doesn't match the schema, it's rejected.
The rejection is logged. The rejection is escalated.
The payload is never routed to a human in a broken state.

## Why contracts exist

Without explicit contracts, inter-agent communication is governed
by convention. Conventions drift. When FRANK's output format changes
because someone updated a prompt, ARI continues routing the output
to Talent Manager without knowing the format has changed.
The Talent Manager sees a malformed shortlist and doesn't know why.

With explicit contracts, the same change causes an immediate rejection
with a specific error, logged with the task ID and correlation ID.
The failure is visible, traceable, and fixable.

## Contract naming

```
[source_agent]_to_[target_agent].schema.json
```

All lowercase. All specialist-to-orchestrator or orchestrator-to-specialist.
No specialist-to-specialist contracts exist — agents don't communicate directly.

## The eight contracts

| File | Source | Target | Payload type |
|------|--------|--------|--------------|
| `jerry_to_ari.schema.json` | JERRY | ARI | `content_batch` |
| `eric_to_ari.schema.json` | ERIC | ARI | `founder_shortlist` |
| `frank_to_ari.schema.json` | FRANK | ARI | `creator_shortlist` |
| `tanmay_to_ari.schema.json` | TANMAY | ARI | `video_shortlist` |
| `ari_to_jerry.schema.json` | ARI | JERRY | `task_assignment` |
| `ari_to_eric.schema.json` | ARI | ERIC | `task_assignment` |
| `ari_to_frank.schema.json` | ARI | FRANK | `task_assignment` |
| `ari_to_tanmay.schema.json` | ARI | TANMAY | `task_assignment` |

## Versioning

Contracts follow semver: `MAJOR.MINOR.PATCH`

- **PATCH** — documentation or description changes. No structural change.
- **MINOR** — new optional fields added. Backwards compatible.
- **MAJOR** — required fields added, removed, or renamed. Breaking change.

Major version bumps require CEO sign-off and a deprecation window of 14 days
before the old version is removed.

The `meta.schema_hash` field (SHA-256 of the schema file) lets ARI detect
when a payload was built against an outdated schema version,
even if the `contract_version` field wasn't updated correctly.

## What happens on rejection

1. ARI detects schema validation failure.
2. ARI logs a `CONTRACT_VIOLATION` entry to its `ACTIONS.log`.
3. ARI escalates to CEO with the failing task ID, source agent, and error detail.
4. The payload is discarded. It is never partially routed.
5. The source agent's `STATE.json` is updated to reflect the delivery failure.

The source agent is responsible for fixing its output and redelivering.
ARI does not retry automatically — a schema validation failure indicates
a structural problem, not a transient failure.
