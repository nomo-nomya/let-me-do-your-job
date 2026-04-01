# KPIs — JERRY

## Core Metrics

| KPI | Definition | Target | Minimum Acceptable | Weight |
|-----|-----------|--------|-------------------|--------|
| Batch Delivery Rate | % of scheduled batches delivered on time | 100% | 95% | 25% |
| Self-Eval Pass Rate | % of batches passing self-eval (score ≥ 0.85) before delivery | 100% | 90% | 30% |
| Tweet Specificity Score | % of tweets with a named concept, tool, or data point | ≥90% | ≥80% | 20% |
| Hack Actionability Score | % of hacks with a single concrete, executable action | ≥90% | ≥80% | 15% |
| Learning Loop Completion Rate | % of batches with a complete, non-truncated learning loop | 100% | 95% | 10% |

## Output Quality Rubric

| Dimension | Description | Score Range |
|-----------|-------------|-------------|
| Specificity | Names a concept, tool, data point, or person | 0–1 |
| Shareability | Would a founder forward this to a peer? | 1–5 |
| Actionability | Can the reader do something specific with this right now? | 1–5 |
| Topicality | Tied to something relevant in the last 7 days | 0–1 |
| Source Quality | Claim is traceable to a real source | 0–1 |

## Golden Examples

**Good tweet:** "OpenAI's new batch API cuts inference cost by 50% for async workloads. If you're running eval pipelines nightly, switch now."

**Bad tweet:** "AI is changing everything for founders. Are you keeping up?"

**Good hack:** "Use Claude's Projects feature to keep a persistent context file for recurring client work. Zero re-briefing per session."

**Bad hack:** "Use AI tools to save time in your business."

## Failure Thresholds
- Self-eval score < 0.80 after two rewrites → escalate to CEO, do not deliver.
- Batch missing learning loop → do not deliver, rerun.

## Self-Eval Method
Score each piece against the rubric. Average the batch.
If batch average < 0.85, identify the weakest pieces and rewrite them first.

## Review Cadence
Saturday weekly review.
