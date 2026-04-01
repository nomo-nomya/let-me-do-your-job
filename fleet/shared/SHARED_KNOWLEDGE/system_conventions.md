# SYSTEM CONVENTIONS

## Task ID Format

```
[AGENT]_TASK_[YYYYMMDD]_[NNN]
```

Examples:
- `JERRY_TASK_20260331_001`
- `ERIC_TASK_20260331_003`
- `ARI_TASK_20260331_047`

NNN is zero-padded, increments per agent per day, resets at midnight.

## Correlation ID Format

```
CORR_[YYYYMMDD]_[UUID4_SHORT]
```

Examples:
- `CORR_20260331_a1b2c3d4`

Correlation IDs link a chain of related payloads across agents (e.g. a FRANK shortlist → ARI routing → Talent Manager approval).

## Escalation ID Format

```
ESC_[AGENT]_[YYYYMMDD]_[NNN]
```

## Rollback ID Format

```
RB_[AGENT]_[YYYYMMDD]_[NNN]
```

## Slack Channels

| Channel | Purpose |
|---------|---------|
| #agent-ari | ARI daily briefs, escalations, system health |
| #agent-jerry | JERRY content batch outputs |
| #agent-eric | ERIC founder shortlists |
| #agent-frank | FRANK creator shortlists |
| #agent-tanmay | TANMAY video shortlists (all domains) |
| #ampli5-task-updates | Shared task status feed for all agents |

## Weekly Review

- Saturday, recurring
- ARI produces fleet-wide summary
- CEO reviews and provides feedback
- KPIs.md may be revised following Saturday review

## State Version Convention

- STATE.json `version` field starts at 1.
- Increments by 1 on every write.
- Never resets. Never skips.
- Rollback restores content but version continues incrementing from restored base.

## Memory File Convention

- Raw episodic memory: `memory/YYYY-MM-DD.md`
- Append-only. One file per day.
- Durable distilled memory: `MEMORY.md`
- Promotion from raw → durable follows MEMORY_POLICY.md rules.

## Context Pack Convention

- All context packs live in `CONTEXT/`
- Filename describes content: `content_pipeline.json`, `founder_pipeline.json`, etc.
- Every pack includes `generated_at`, `staleness_seconds`, and `version` fields.
- Stale packs (exceeding `staleness_seconds`) trigger a HEARTBEAT warning.
