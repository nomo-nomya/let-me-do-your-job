# COST CAPS — ARI

## Token Limits
| Operation | Soft Cap | Hard Cap | Action if Exceeded |
|-----------|---------|---------|-------------------|
| Standard routing cycle | 5,500 tokens | 12,000 tokens | Log warning; drop non-essential context |
| Daily brief generation | 8,000 tokens | 15,000 tokens | Truncate to key metrics only |
| Weekly report | 15,000 tokens | 25,000 tokens | Log warning; summarise rather than enumerate |
| Escalation generation | 3,000 tokens | 6,000 tokens | Hard limit — escalations must be concise |

## Daily Token Budget
50,000 tokens/day soft cap. 100,000 tokens/day hard cap.
If soft cap reached: log warning to CEO.
If hard cap reached: pause non-critical operations, escalate immediately.

## Cost Monitoring
Token usage logged in every ACTIONS.log entry.
Weekly token summary included in Saturday report.
