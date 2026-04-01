# NAMING CONVENTIONS

## Agent Code Names

All uppercase. Single word. No punctuation.

| Code Name | Full Description |
|-----------|-----------------|
| ARI | Master Orchestrator |
| JERRY | Content Machine |
| ERIC | Founder Discovery |
| FRANK | Finance Creator Scout |
| TANMAY | Viral Video Sourcing |
| ARYA | PR + AEO Intelligence (Phase 2) |

## File Names

All uppercase for governance files: `SOUL.md`, `KPIs.md`, `GUARDRAILS.md`
All lowercase for data files: `state.json` (when referenced in configs)
Canonical filename in repo: uppercase as specified in the architecture.

## Schema Files

Lowercase, underscore-separated, descriptive:
`jerry_to_ari.schema.json`
`state.schema.json`
`actions_log_entry.schema.json`

## Payload Types

Snake_case, descriptive, lowercase:
- `content_batch`
- `founder_shortlist`
- `creator_shortlist`
- `video_shortlist`
- `task_assignment`
- `daily_brief`
- `escalation`

## Playbook Files

Snake_case: `content_batch_weekly.md`, `founder_scan.md`

## Log Entries (ACTIONS.log)

JSONL. One entry per line. No trailing commas. Parseable with `jq`.

## Folder Structure

Agent folder names match agent code names exactly: `fleet/agents/ARI/`
Never abbreviate. Never lowercase agent folders.
