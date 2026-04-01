# TOOLS — TANMAY

## Allowed Tools

| Tool | Purpose | Access Level | Notes |
|------|---------|-------------|-------|
| Instagram scraper | Discover viral finance/AI/biohacking reels | Read-only | NodeMaven proxy + Brave API |
| YouTube scraper | Discover viral videos (pending YouTube API) | Read-only | YouTube Data API v3 pending |
| Web search | Cross-reference creators and verify account health | Read | Brave API |
| OpenClaw scheduler | Trigger daily scan | Read trigger | |

## Permission Boundaries
Read-only across all platforms. No interactions with content or creators.

## Forbidden Tool Actions
- No posting, liking, commenting, or following on any platform.
- No access to TikTok API (scan only via Brave search proxy if needed).
- No access to founder or financial databases.

## Failure Fallbacks
- Instagram scraper unavailable: YouTube-only scan. Flag degraded_mode: true.
- Both unavailable: empty shortlist + TOOL_FAILURE escalation.
