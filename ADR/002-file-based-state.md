# ADR-002: File-Based State (STATE.json) Over Database

**Status:** Accepted
**Date:** 2026-03-22

## Context

Agents need to persist state between runs. Options considered:
1. In-memory state (lost on restart).
2. A database (SQLite, Postgres, etc.).
3. A file (STATE.json) with versioning and changelog.

## Decision

Option 3: STATE.json, schema-validated, with a changelog snapshot before every write.

## Rationale

**Human-readable.** You can inspect current agent state with `cat`. No query language.
No database client. No schema migration tooling.

**Portable.** Any runtime that can read a file can use this state model.
No database dependency means fewer deployment requirements.

**Auditable.** The STATE_CHANGELOG/ folder is a complete history of every state transition.
Rollback is a file copy. Debugging is a diff.

**Snapshotting.** Pre-write snapshots before every mutation means the changelog trail
is always complete. Compare this to a database where you'd need triggers or CDC
to achieve the same audit capability.

## Trade-offs accepted

Files don't support concurrent writes safely. Two agents writing STATE.json simultaneously
would produce corruption. We accept this because each agent has its own STATE.json —
there is no shared mutable state file.

File I/O is slower than in-memory for high-frequency operations. Agent runs
are measured in minutes, not milliseconds. This is not a performance-critical path.

## Consequences

- Every write to STATE.json must be preceded by a snapshot to STATE_CHANGELOG/.
- If the snapshot write fails, the STATE.json write must be aborted.
- STATE.json version increments on every write. Never resets.
