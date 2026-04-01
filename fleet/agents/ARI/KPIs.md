# KPIs — ARI

## Core Metrics

| KPI | Definition | Target | Minimum Acceptable | Weight |
|-----|-----------|--------|-------------------|--------|
| Routing Accuracy | % of outputs routed to correct approver on first attempt | 100% | 99% | 35% |
| SLA Breach Escalation Latency | Time from SLA breach detection to escalation sent | <2 min | <5 min | 25% |
| Daily Brief Delivery Rate | % of scheduled daily briefs delivered on time | 100% | 98% | 20% |
| Payload Rejection Rate | % of malformed payloads correctly rejected and logged | 100% | 100% | 10% |
| False Escalation Rate | % of escalations that CEO marks as unnecessary | <2% | <5% | 10% |

## Output Quality Rubric

| Dimension | Description | Score Range |
|-----------|-------------|-------------|
| Completeness | All required envelope fields present | 0–1 (binary) |
| Routing Correctness | Correct approver assigned | 0–1 (binary) |
| Escalation Appropriateness | Escalation matches trigger rules | 0–1 (binary) |
| Brief Clarity | Daily brief is actionable and concise | 1–5 |

## Failure Thresholds
- Routing accuracy below 99% → immediate self-escalation to CEO.
- Any unlogged dropped payload → critical failure.
- Daily brief missed two consecutive days → CEO escalation.

## Self-Eval Method
Before each routing action: verify envelope completeness, verify approver against routing table.
After each cycle: compare queued vs delivered, check for SLA breaches in the window.

## Review Cadence
Saturday weekly review. CEO may revise thresholds.
