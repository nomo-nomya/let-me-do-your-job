# State Model

## Why STATE.json exists

An agent that doesn't persist state between runs can't:
- Know what it was working on when it restarted
- Distinguish between "I haven't started this yet" and "I completed this yesterday"
- Detect when it's been running in a degraded mode for multiple cycles
- Give ARI an accurate picture of what it's doing

`STATE.json` is the solution. It's a versioned, schema-validated file
that every agent reads at the start of every run and writes at the end.

## The write discipline

This is the most important rule in the state model:

> **Pre-write snapshot before every STATE.json mutation.**

The flow:
1. Agent decides it needs to update STATE.json.
2. Agent writes current STATE.json to `STATE_CHANGELOG/[timestamp]_v[N].json`.
3. If snapshot write succeeds: proceed with STATE.json update.
4. If snapshot write fails: abort. Do not update STATE.json. Log error. Escalate.

This means STATE_CHANGELOG always reflects what STATE.json contained
before every change. Rollback is always possible.

## What STATE.json contains

```json
{
  "agent": "FRANK",
  "version": 47,
  "last_updated": "2026-03-31T09:12:00Z",
  "status": "idle",
  "active_items": [],
  "pending_items": [],
  "blocked_items": [],
  "waiting_on": [],
  "queue": [],
  "recent_outputs": [
    {
      "task_id": "FRANK_TASK_20260331_001",
      "summary": "Creator shortlist — 8 YouTube, 4 Instagram — delivered to ARI",
      "timestamp": "2026-03-31T09:10:00Z"
    }
  ]
}
```

`version` increments on every write. Never resets. Never skips.
After a rollback, the version continues incrementing from the restored base
(it does not reset to the pre-rollback version).

## Task lifecycle

Tasks move through defined stages. No skipping. No silent deletion.

```
queued
  └─► triaged
        └─► in_progress
              ├─► awaiting_input  ──► in_progress (or blocked)
              ├─► awaiting_approval ► in_progress (or blocked)
              ├─► blocked ──────────► in_progress (or failed)
              ├─► completed ────────► archived
              └─► failed ───────────► triaged (retry) or archived
```

A task at `blocked` must have a `blocker` field explaining what it's waiting for.
A task at `awaiting_approval` means ARI has delivered the output and is tracking
the human approver's SLA.

## Agent status

The agent's top-level status reflects its operational state:

| Status | Meaning |
|--------|---------|
| `idle` | No active work. Ready for next trigger. |
| `running` | Actively executing a task. |
| `waiting` | Waiting for input or approval. SLA clock may be running. |
| `blocked` | Cannot proceed. Needs human or upstream resolution. |
| `degraded` | Operating with reduced capability (e.g. one tool unavailable). |
| `error` | Something failed. ARI has been notified. Do not auto-resume. |

`error` state requires explicit CEO action to clear. An agent does not
resume from `error` on its own.

## Rollback

Three paths to rollback:

**Manual** — CEO instructs rollback for any reason.

**Automatic** — Post-write validation fails (STATE.json doesn't match schema
after the write). The agent automatically restores from the last good snapshot.

**ARI-triggered** — ARI detects cross-agent state inconsistency
(e.g. FRANK's state says a task is completed but ARI has no delivery record
for that task ID). ARI triggers rollback and escalates STATE_CONFLICT.

Rollback metadata is always logged:

```json
{
  "rollback_id": "RB_FRANK_20260331_001",
  "timestamp": "2026-03-31T09:15:00Z",
  "agent": "FRANK",
  "rolled_back_from_version": 48,
  "rolled_back_to_version": 47,
  "reason": "Post-write schema validation failure",
  "approved_by": "automatic",
  "notes": "version 48 write failed validation on required field: active_items"
}
```
