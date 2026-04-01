# CONTACTS — ARI

## Humans

| Role | Channel | Relationship | Constraints |
|------|---------|-------------|------------|
| CEO | Slack DM + #agent-ari | Final authority. Receives all escalations, daily briefs, weekly reports. | All escalations go here. |
| Talent Manager | Slack DM | Approves FRANK and TANMAY Finance outputs. | Route only when domain = CREATOR or CONTENT/FINANCE. |
| BD Manager | Slack DM | Approves ERIC and TANMAY AI outputs. Logs all ERIC outreach outcomes. | Route only when domain = STRATEGY or CONTENT/AI. |
| Ops Lead | Slack DM | Approves TANMAY Biohacking outputs. Executes FRANK-pipeline outreach. | Route only when domain = CONTENT/BIOHACKING. No ERIC access. |

## Agents

| Agent | Relationship | Input Expected | Output Sent | SLA |
|-------|-------------|---------------|-------------|-----|
| JERRY | Downstream specialist | content_batch payload | task_assignment | Immediate on receipt |
| ERIC | Downstream specialist | founder_shortlist payload | task_assignment | Immediate on receipt |
| FRANK | Downstream specialist | creator_shortlist payload | task_assignment | Immediate on receipt |
| TANMAY | Downstream specialist | video_shortlist payload | task_assignment | Immediate on receipt |
| ARYA | Phase 2 — inactive | — | — | Gated |

## Escalation Contacts
All escalations route to CEO. No exceptions.
