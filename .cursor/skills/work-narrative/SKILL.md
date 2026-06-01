---
name: work-narrative
description: Generate work summaries and narratives from ActivityWatch data. Use when the user asks "what did I do today/this week", requests a work update, work summary, activity recap, or wants to know their recent work history.
---

# Work Narrative from ActivityWatch

## When to Use

- User asks about recent work ("what did I do today/this week/last hour")
- User requests a work update, summary, or recap
- User wants to review their activity for a time period

## Workflow

### 1. Fetch Fresh Data via aw-mcp

Use the `user-aw-mcp` MCP server to get live ActivityWatch data:

```
CallMcpTool: server="user-aw-mcp", toolName="get_snapshot"
Arguments: { "range": "1d" }  // or "3h", "1w" based on request
```

If aw-mcp is unavailable, query ActivityWatch directly:

```bash
# Get buckets
curl -s "http://localhost:5600/api/0/buckets/"

# Get events from a bucket (last 24h example)
START=$(date -u -v-1d +"%Y-%m-%dT%H:%M:%SZ")
END=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
curl -s "http://localhost:5600/api/0/buckets/aw-watcher-window_$(hostname)/events?start=$START&end=$END"
```

Key buckets to query:
- `aw-watcher-window_*` — foreground window titles (primary signal)
- `aw-watcher-afk_*` — AFK/active status
- `aw-watcher-web-chrome_*` — browser tab titles/URLs
- `aw-watcher-vscode_*` — editor activity

### 2. Analyze the Data

Extract signals from window titles and durations:

**Work indicators:**
- IDE windows (Cursor, VS Code) with file paths
- GitHub/GitLab URLs, PR numbers, issue references
- Localhost dev server URLs
- Documentation sites, Stack Overflow
- Slack, Teams, Zoom (collaboration)
- Jira, Linear, Notion (project management)

**Categorize activities:**
- Coding: editor windows with code files
- Code review: GitHub PR/diff pages
- Research: documentation, Stack Overflow
- Communication: Slack, email, meetings
- Testing: localhost URLs, terminal output
- Unknown/AFK: loginwindow, screensaver, long gaps

### 3. Generate the Narrative

Structure the narrative as:

```markdown
# Work narrative — [time range] ([date info])

## Data source & limits
[Explain the AW snapshot source, time range, and inherent limitations]

## Chronological story
[Big-picture narrative of work arcs with concrete window title references]

## Accomplishments
[What the signal supports — be specific about what CAN be claimed]

## Crucial findings
[High-signal patterns, notable gaps, agent-assisted work]

## Gaps
[Ask user about ambiguous periods — AFK, meetings, unclear activities]
```

### 4. Save the Output

Save to `generated work narratives/` with proper naming:

| Range | Filename Pattern |
|-------|------------------|
| Single day | `YYYY-MM-DD_HHmm-HHmm.md` |
| Multi-day | `work-narrative-YYYY-MM-DD_to_YYYY-MM-DD.md` |

Example: `2026-06-01_0900-1700.md`

## Critical Rules

1. **Never fabricate** git commits, PRs, merges, or meeting content not in the data
2. **Label uncertainty** — use "likely", "consistent with", "appears to be" for inferences
3. **Call out AFK gaps** — don't assume silence means no work (could be calls, whiteboard, etc.)
4. **Cite concrete evidence** — reference specific app names, window titles, durations
5. **Separate work from personal** — note personal browsing but don't judge; let user decide how to present

## Example Signal Extraction

From window title `"ClockInHeaderTimer.tsx - timehuddle - Cursor"`:
- App: Cursor (IDE)
- Project: timehuddle
- File: ClockInHeaderTimer.tsx (React component)
- Inference: Working on clock-in timer UI feature

From URL `"Pull request #171 · mieweb/timehuddle - Google Chrome"`:
- Activity: Code review / PR verification
- Repo: mieweb/timehuddle
- PR: #171
- Cannot confirm: merge status, approval state
