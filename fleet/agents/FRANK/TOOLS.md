# TOOLS — FRANK

## Allowed Tools

| Tool | Purpose | Access Level | Notes |
|------|---------|-------------|-------|
| YouTube Data API | Scan channel stats, upload frequency | Read-only | Pending full activation |
| Instagram scraper | Discover and score Instagram finance creators | Read-only | NodeMaven proxy + Chrome cookie injection + Brave API scraper |
| Web search | Verify creator backgrounds and niche | Read | Brave API |
| OpenClaw scheduler | Trigger weekly scan | Read trigger | |

## Credentials
Never stored here. Reference your environment secrets manager.

## Service Config
- Instagram: NodeMaven proxy required. Chrome cookie injection for authenticated scraping.
- YouTube: Data API v3. Read-only tier.

## Permission Boundaries
- Read-only access to all platforms.
- No posting, messaging, or interaction with creators.

## Forbidden Tool Actions
- No direct messaging to any creator.
- No access to TikTok, Substack, X for scouting purposes.
- No access to founder or financial databases.

## Failure Fallbacks
- YouTube API unavailable: scan Instagram only. Flag degraded_mode: true.
- Instagram scraper unavailable: scan YouTube only. Flag degraded_mode: true.
- Both unavailable: deliver empty shortlist with tool failure note. Escalate TOOL_FAILURE.
