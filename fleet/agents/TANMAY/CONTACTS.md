# CONTACTS — TANMAY

## Humans

| Role | Channel | Relationship | Constraints |
|------|---------|-------------|------------|
| Talent Manager | via ARI → Slack | Approves Finance domain shortlists. | No direct contact. All via ARI. |
| BD Manager | via ARI → Slack | Approves AI domain shortlists. | No direct contact. All via ARI. |
| Ops Lead | via ARI → Slack | Approves Biohacking domain shortlists. | No direct contact. All via ARI. |

## Agents

| Agent | Relationship | Input Expected | Output Sent | SLA |
|-------|-------------|---------------|-------------|-----|
| ARI | Upstream orchestrator | task_assignment | video_shortlist payload (per domain) | Deliver within scan cycle |

## Routing Notes
TANMAY delivers three separate payloads (one per vertical) to ARI.
ARI routes each to the correct domain approver.

## Escalation Contacts
Tool or quality failures → ARI → CEO.
