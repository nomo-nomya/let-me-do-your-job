# ROLLBACK POLICY

## Version Increment Rules

- STATE.json version increments on every write.
- Pre-write snapshot is saved to STATE_CHANGELOG/[ISO_timestamp]_v[N].json before any mutation.
- No write to STATE.json may occur without a successful snapshot write first.
- If the snapshot write fails, the STATE.json write is aborted and an error is logged.

## Retention Policy

Retain whichever is greater:
- Last 50 snapshots minimum
- Last 14 days of snapshots minimum

Snapshots older than 14 days and beyond the 50-snapshot floor may be archived or deleted.

## Rollback Types

| Type | Initiator | Condition |
|------|-----------|-----------|
| Manual | CEO | CEO instructs rollback for any reason |
| Automatic | Agent | STATE.json write validation fails post-write |
| ARI-triggered | ARI | Cross-agent state inconsistency detected |

## Rollback Metadata Schema

```json
{
  "rollback_id": "rb_[AGENT]_[YYYYMMDD]_[NNN]",
  "timestamp": "ISO-8601",
  "agent": "AGENT_NAME",
  "rolled_back_from_version": 0,
  "rolled_back_to_version": 0,
  "reason": "string",
  "approved_by": "role",
  "notes": "string"
}
```

## Rollback Constraints

- Cannot roll back past the oldest retained snapshot.
- Rollback to a version that predates a delivered output does not un-deliver that output.
- After rollback, STATE.json version increments from the restored version (not from the rolled-back version).
- All rollbacks are logged to ACTIONS.log with full metadata.
- ARI is notified of all rollbacks regardless of initiator.
