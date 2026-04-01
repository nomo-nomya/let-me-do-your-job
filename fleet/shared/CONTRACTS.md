# CONTRACTS

## Purpose

Define the envelope and payload schema for every inter-agent communication.
All outputs must conform to the relevant contract before ARI will route them.

## Versioning Rules

- Schema files follow semver: MAJOR.MINOR.PATCH
- Breaking changes require MAJOR bump and CEO sign-off.
- All agents must validate inbound payloads against the current schema version.
- Deprecated versions are retained for 14 days then removed.

## Naming Convention

`[source_agent]_to_[target_agent].schema.json`

All lowercase. Underscore-separated. Source and target use agent code names.

## Required Envelope Fields

Every payload must include:

| Field | Type | Description |
|-------|------|-------------|
| contract_version | string | Semver of the schema used |
| source_agent | string | Sending agent code name |
| target_agent | string | Receiving agent code name |
| payload_type | string | Categorises the payload content |
| timestamp | ISO-8601 | Time of payload creation |
| task_id | string | Format: [AGENT]_TASK_[YYYYMMDD]_[NNN] |
| correlation_id | string | Trace ID linking related payloads |
| payload | object | Domain-specific content |

## Optional Envelope Fields

| Field | Type | Description |
|-------|------|-------------|
| priority | enum | low / normal / high / critical |
| requires_ack | boolean | Whether ARI must confirm receipt |
| meta.confidence | float 0–1 | Agent self-confidence in output |
| meta.staleness_seconds | int | Age of source data at time of send |
| meta.schema_hash | string | SHA-256 of the schema file used |

## Error Handling

- Malformed payloads must be rejected before processing begins.
- Rejection is logged to ACTIONS.log with FLAG: CONTRACT_VIOLATION.
- ARI is notified of all rejections.
- Rejected payloads are never silently dropped.

## Schema Registry

| Contract File | Source | Target | Payload Type | Version |
|--------------|--------|--------|--------------|---------|
| jerry_to_ari.schema.json | JERRY | ARI | content_batch | 1.0.0 |
| eric_to_ari.schema.json | ERIC | ARI | founder_shortlist | 1.0.0 |
| frank_to_ari.schema.json | FRANK | ARI | creator_shortlist | 1.0.0 |
| tanmay_to_ari.schema.json | TANMAY | ARI | video_shortlist | 1.0.0 |
| ari_to_jerry.schema.json | ARI | JERRY | task_assignment | 1.0.0 |
| ari_to_eric.schema.json | ARI | ERIC | task_assignment | 1.0.0 |
| ari_to_frank.schema.json | ARI | FRANK | task_assignment | 1.0.0 |
| ari_to_tanmay.schema.json | ARI | TANMAY | task_assignment | 1.0.0 |
