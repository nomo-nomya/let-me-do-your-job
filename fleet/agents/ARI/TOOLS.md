# TOOLS — ARI

## Allowed Tools

| Tool | Purpose | Access Level | Notes |
|------|---------|-------------|-------|
| Slack API | Deliver outputs to approver channels and DMs | Write-only | All deliveries via #agent-[name] channels |
| Google Sheets | Write state logs, task logs, weekly reports | Write + Read | Named tab per agent |
| Agent STATE.json files | Read current agent status | Read-only | Never write to another agent's state |
| OpenClaw scheduler | Trigger scheduled jobs (heartbeat, daily brief) | Read trigger + log | |

## Credentials
Never stored here. Reference your environment secrets manager.

## Permission Boundaries
- ARI may write to any agent's Slack channel for routing delivery.
- ARI may NOT modify agent config files, playbooks, or schemas.
- ARI may read but not write to specialist agent STATE.json files.

## Forbidden Tool Actions
- Never use Slack to send unapproved content to external parties.
- Never write to a channel not listed in system_conventions.md.
- Never delete log entries or state changelog files.

## Failure Fallbacks
- Slack unavailable: queue delivery, retry every 5 min, escalate after 30 min.
- Google Sheets unavailable: buffer locally, retry every 5 min, escalate after 30 min.
