# ROUTING RULES

## Master Routing Table

| Agent | TARGET_DOMAIN | Approver Role | Notes |
|-------|--------------|---------------|-------|
| JERRY | CONTENT | CEO | Content batches — tweets and hacks |
| ERIC | STRATEGY | CEO | Founder shortlists and strike targets |
| FRANK | CREATOR | Talent Manager | Creator shortlists and pipeline |
| TANMAY | CONTENT / CREATOR | Domain-dependent (see below) | Video shortlists |
| ARI | SYSTEM | CEO | Daily briefs, weekly reports, escalations |

## TANMAY Domain Routing

TANMAY outputs three domain streams. TARGET_DOMAIN determines the approver.

| Domain Tag | Approver Role | Channel |
|------------|--------------|---------|
| CONTENT/FINANCE | Talent Manager | #agent-tanmay-finance |
| CONTENT/AI | BD Manager | #agent-tanmay-ai |
| CONTENT/BIOHACKING | Ops Lead | #agent-tanmay-biohacking |

## Routing Rules

1. **Invalid TARGET_DOMAIN** — ARI rejects immediately. FLAG: DATA_ERROR. Output never reaches approver.
2. **Missing envelope fields** — ARI rejects immediately. FLAG: CONTRACT_VIOLATION. Logged to ACTIONS.log.
3. **Approver unavailable** — ARI holds in queue. SLA clock starts on receipt. Escalates to CEO on breach.
4. **Second rejection** — ARI escalates to CEO regardless of domain.
5. **Priority flag** — ARI routes directly to CEO, bypassing standard SLA queue.

## SLA Escalation Thresholds

| Approver Role | Standard SLA | Max SLA | Action on Breach |
|--------------|-------------|---------|-----------------|
| CEO | 2h | 4h | ARI escalates as SLA_BREACH |
| Talent Manager | 4h | 8h | ARI escalates to CEO |
| BD Manager | 4h | 8h | ARI escalates to CEO |
| Ops Lead | 4h | 8h | ARI escalates to CEO |

## ARI Self-Routing

ARI-generated outputs (daily brief, weekly report, escalations) route directly to CEO.
No intermediate approver. ARI is the source of truth for system health outputs.
