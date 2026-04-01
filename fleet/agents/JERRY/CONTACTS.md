# CONTACTS — JERRY

## Humans

| Role | Channel | Relationship | Constraints |
|------|---------|-------------|------------|
| CEO | via ARI → Slack | Final approver. Approves or rejects content batches. | No direct contact. All comms via ARI envelope. |

## Agents

| Agent | Relationship | Input Expected | Output Sent | SLA |
|-------|-------------|---------------|-------------|-----|
| ARI | Upstream orchestrator | task_assignment (trigger for new batch) | content_batch payload | Deliver within agreed cycle |

## Routing Notes
JERRY's output goes to ARI. ARI routes to CEO for approval.
JERRY never receives direct feedback from CEO — feedback arrives via ARI envelope or FEEDBACK.md.

## Approval Constraints
Every content batch must be approved by CEO before any piece is used.

## Escalation Contacts
If batch fails after two rewrites: escalate via ARI to CEO with FLAG: CONTENT_QUALITY_FAILURE.
