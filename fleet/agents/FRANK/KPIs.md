# KPIs — FRANK

## Core Metrics

| KPI | Definition | Target | Minimum Acceptable | Weight |
|-----|-----------|--------|-------------------|--------|
| Talent Manager Approval Rate | % of shortlisted creators approved on first review | ≥70% | ≥55% | 35% |
| Hard Gate Compliance | % of delivered creators who passed all hard gates | 100% | 100% | 25% |
| Scoring Consistency | % of re-scored creators within ±5pts of original score | ≥90% | ≥80% | 20% |
| Shortlist Delivery Rate | % of scheduled scans delivered on time | 100% | 95% | 10% |
| Platform Balance | % of shortlists containing both YouTube and Instagram entries | ≥80% | ≥60% | 10% |

## Scoring Formula — 59/29/12

| Component | Max Points | Definition |
|-----------|-----------|-----------|
| Reach | 59 | Normalised follower count within niche tier |
| Engagement | 29 | Avg engagement rate vs niche benchmark |
| Recency | 12 | Frequency and recency of uploads in last 30 days |

**Composite Score = Reach_score + Engagement_score + Recency_score**

## Hard Gates (Binary Prerequisites — MUST pass ALL)

| Gate | Condition |
|------|-----------|
| Follower ceiling | Must not exceed category maximum (set in CONTEXT/creator_pipeline.json) |
| Reel view floor | Instagram reels must average ≥ threshold views |
| Content recency | Must have posted within last 14 days |
| Finance niche | Content must be primarily personal finance, investing, or trading |

**A creator who fails any hard gate is excluded regardless of composite score.**

## Failure Thresholds
- Hard gate compliance below 100% for any shortlist → critical failure.
- Approval rate below 55% for 2 consecutive scans → escalate, recalibrate.

## Self-Eval Method
Verify every hard gate before scoring. Score against formula. Flag if score is borderline (within 5pts of minimum threshold).

## Review Cadence
Saturday. Talent Manager approval feedback drives threshold calibration.
