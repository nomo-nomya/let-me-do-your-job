# TOOLS — ERIC

## Allowed Tools

| Tool | Purpose | Access Level | Notes |
|------|---------|-------------|-------|
| X API (read) | Scan founder activity, posts, replies | Read-only | No write access |
| Product Hunt API | Scan new launches and maker profiles | Read-only | Focus on makers, not products |
| Web search | Verify signals and founder backgrounds | Read | Brave API |
| OpenClaw scheduler | Trigger daily scan | Read trigger | |

## Credentials
Never stored here. Reference your environment secrets manager.

## Permission Boundaries
- Read-only access to all external platforms.
- No posting, messaging, or interaction on any platform.
- No access to creator databases (FRANK's domain).

## Forbidden Tool Actions
- No interaction with founders on any platform.
- No scraping of LinkedIn or any non-approved platform.
- No access to financial or trading data.

## Failure Fallbacks
- X API unavailable: scan Product Hunt only. Flag degraded_mode: true in payload.
- Product Hunt API unavailable: scan X only. Flag degraded_mode: true.
- Both unavailable: do not fabricate. Deliver empty shortlist with tool failure note. Escalate.
