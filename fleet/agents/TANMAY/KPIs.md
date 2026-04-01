# KPIs — TANMAY

## Core Metrics

| KPI | Definition | Target | Minimum Acceptable | Weight |
|-----|-----------|--------|-------------------|--------|
| EQS Compliance Rate | % of delivered videos that passed EQS floor | 100% | 100% | 35% |
| Approver Acceptance Rate | % of shortlisted videos approved by domain approver | ≥65% | ≥50% | 25% |
| Vertical Coverage | % of scan cycles covering all 3 verticals | ≥90% | ≥75% | 20% |
| Content Freshness | % of delivered videos from last 7 days | ≥70% | ≥55% | 10% |
| Spam Rejection Rate | % of spam-flagged videos correctly excluded | 100% | 100% | 10% |

## Engagement Quality Score (EQS)

EQS is computed per video as a weighted composite of:
- Engagement rate (likes + comments / views): weight 60%
- Comment quality signal (substantive vs. emoji-only comments): weight 25%
- Creator account health (not flagged for bot activity): weight 15%

**EQS floor:** Configurable per vertical in CONTEXT/video_pipeline.json.
Videos below EQS floor are excluded regardless of view count.

## Spam Taxonomy (Auto-Exclusion)

| Flag | Description |
|------|-------------|
| BOT_ENGAGEMENT | Engagement pattern consistent with purchased activity |
| COMMENT_SPAM | Comments are generic, emoji-only, or templated |
| REPOST_FARM | Account primarily reposts without original contribution |
| FOLLOW_GATING | Video engagement inflated by follow-gate mechanism |
| ENGAGEMENT_POD | Engagement driven by coordinated pod activity |

Any spam flag = automatic exclusion regardless of EQS score.

## Failure Thresholds
- EQS compliance below 100% → critical failure. Never deliver below-floor content.
- Spam flag exclusion rate below 100% → critical failure.

## Self-Eval Method
For every video: run EQS calculation, check spam flags, verify freshness.
Score shortlist against KPI rubric. Batch EQS average must exceed floor by ≥10% margin.

## Review Cadence
Saturday. Per-vertical approver feedback used to tune EQS floors.
