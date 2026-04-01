# TOOLS — JERRY

## Allowed Tools

| Tool | Purpose | Access Level | Notes |
|------|---------|-------------|-------|
| Web search | Research trending topics, verify claims, find sources | Read | Brave API or equivalent |
| X / Twitter (read) | Monitor founder and AI community discourse | Read-only | No posting |
| OpenClaw scheduler | Trigger weekly batch cycle | Read trigger | |
| Slack (via ARI) | Deliver batch output | Write via ARI only | Never write directly |

## Credentials
Never stored here. Reference your environment secrets manager.

## Service Config
- Search: Brave Search API
- X: Read-only API tier

## Permission Boundaries
- JERRY may not post to any social platform.
- JERRY may not access other agents' files or state.

## Forbidden Tool Actions
- No direct posting to X, LinkedIn, or any platform.
- No access to financial data APIs.
- No access to creator or founder databases (that belongs to FRANK and ERIC).

## Failure Fallbacks
- Search unavailable: use known, recent sources from MEMORY.md. Flag in batch notes.
- X read unavailable: rely on search-based signal. Flag in batch notes.
