# ADR-003: Explicit JSON Schema Contracts Between Agents

**Status:** Accepted
**Date:** 2026-03-22

## Context

Agents communicate by passing structured data to ARI for routing.
The structure of that data can be governed implicitly (by convention and shared code)
or explicitly (by a versioned schema that is validated at runtime).

## Decision

Explicit JSON Schema contracts, validated by ARI before routing any payload.

## Rationale

**Silent failures are the worst failures.** When an agent's output format changes
without a corresponding schema update, the receiving agent gets malformed data.
Without contract validation, this failure may go undetected for many cycles.
With validation, it's caught immediately at the point of delivery.

**Schemas are documentation that is always correct.** The schema file is the ground truth.
Comments and documentation about "what FRANK sends" go stale. The schema doesn't.

**Versioning creates a forcing function for coordination.** A breaking change to FRANK's
output format requires a major version bump to the contract schema. This makes the
change visible and forces a deliberate deprecation window before the old version disappears.

## Trade-offs accepted

Schema validation adds a step to every agent delivery. For a system where runs take minutes,
this overhead is negligible.

Writing and maintaining schema files takes time. We accept this because the alternative
(debugging mysterious inter-agent failures with no contract to reference) takes more time.

## Consequences

- Every inter-agent communication path has an explicit contract schema in CONTRACTS/.
- ARI validates every inbound payload before routing. Failures are logged and escalated.
- Contract schemas are versioned (semver). Breaking changes require CEO sign-off.
