# Checklist for Generating a Near-Perfect Work Narrative

Use this checklist when preparing data for an AI agent and when reviewing the narrative it produces. A “perfect” narrative is **honest, evidence-backed, and insightful** — it tells the story of the work (intent, friction, shipping, gaps), not just hours and app totals.

**Canonical references:**

- [`prompts.md`](../prompts.md) — analysis steps and output structure (Prompt 1)
- [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) — why each data source matters
- [`.cursor/rules/activitywatch-prompting.mdc`](../.cursor/rules/activitywatch-prompting.mdc) — workspace rules (no invented git/PR/meeting content)

---

## Part 1 — Data you should have ready (human / pipeline)

Check off what you can supply **before** asking the agent. More checked items = fewer gaps and stronger “shipped” claims.

### Required minimum

- [ ] **ActivityWatch snapshot JSON** for the window (`range`, `events`, `summary`, `eventCount`)
- [ ] Snapshot covers the **full period** you care about (start/end match your question)
- [ ] **`prompts.md` Prompt 1** (or equivalent instructions) included in the agent request

### High impact supplements (do these first)

- [ ] **Git log** for repos touched in the window (paths or repo list specified)
- [ ] Commit messages describe **what was built and why** (`feat`, `fix`, `docs`, … — not “WIP” / “updates”)
- [ ] Commits at **meaningful checkpoints** (not only one end-of-day blob)
- [ ] Issue/ticket IDs in commits when they exist (`closes #42`)

### Meetings and intent

- [ ] **Meeting transcript or 3–5 bullet post-meeting note** (date + meeting type in title)
- [ ] Or explicit note: “call content unknown” if you have nothing else

### Shipping and traceability

- [ ] **Issue tracker** used consistently; titles are plain-English goals
- [ ] Issues **closed** when done (closed = confirmed accomplishment)
- [ ] **Pull requests** for meaningful features, with descriptions summarizing what/why
- [ ] PRs/issues referenced in commits so AW browser time links to git

### Gaps the snapshot cannot explain

- [ ] **Daily or per-session work log** for the range (what shipped, blockers, planned days off)
- [ ] Log entries for **watcher-off days** vs **planned time off**

### ActivityWatch hygiene

- [ ] `aw-watcher-window` and `aw-watcher-afk` start on login
- [ ] **Browser extension** installed in every browser you use (Chrome, Arc, Firefox, …)
- [ ] AW web UI checked: watchers recording during work hours
- [ ] Planned offline days documented in the work log

### Nice-to-have (medium effort, fills specific blind spots)

- [ ] **IDE context**: project folder names match repo names; Cursor plan files named descriptively
- [ ] **Terminal titles** show working directory (e.g. iTerm full path)
- [ ] **Figma** files named with project + date; version comments on meaningful changes
- [ ] **Deployed app** event logging or lightweight analytics (active testing vs tab left open)
- [ ] **Work update video** transcript or summary pushed next to the log

---

## Part 2 — What to give the agent (one request bundle)

- [ ] Snapshot JSON (file path or paste)
- [ ] Timezone / locale if not obvious from timestamps
- [ ] List of **git repos** to cross-reference (with paths if not inferable from window titles)
- [ ] Optional: work log, meeting notes, PR/issue URLs, prior narrative for continuity
- [ ] Explicit window: “last hour / today / May 13 9:38–13:10” etc.

**Do not ask the agent to invent:** commits, merges, PR reviews, or meeting discussions that are not in the snapshot or attached sources.

---

## Part 3 — Agent analysis checklist (from `prompts.md`)

The agent should complete these steps **before** writing prose.

### Structure

- [ ] Parse `range`; note timezone
- [ ] List every **day with events**; list **days with zero events** (gaps)
- [ ] Top apps from `summary`; note watchers present (`window`, `web`, `afk`)

### Strong signals extracted

- [ ] **Editor titles** grouped by project (`filename — project`)
- [ ] Ongoing vs one-session files; **Cursor plan files** noted by feature name
- [ ] **Browser**: GitHub issue/PR titles, deployed app URLs, localhost ports, docs/issue trackers
- [ ] **Terminal** titles: cwd, visible commands (`npm run dev`, `git push`, …)
- [ ] **Calls**: start, duration, title/ID only — **no invented agenda**
- [ ] **Multiple localhost ports** same day → integration testing called out

### Per day (when multi-day)

- [ ] Editor projects/files for that day
- [ ] Meaningful browser tabs + approximate duration
- [ ] Local dev servers running
- [ ] Calls that day
- [ ] Combined interpretation (what it *suggests*, not proof)

### Friction and pacing (insights stats usually miss)

- [ ] Long single-file sessions (>30 min), especially config files
- [ ] Repeated short visits to same URL/file (research loop)
- [ ] Docs/Stack Overflow + editor together
- [ ] AI tools alongside a specific project
- [ ] Same files many days without completion signal
- [ ] Low day → surge day pattern noted as observation, not diagnosis

### Cross-reference (when git/log supplied)

- [ ] Align commit timestamps with AW sessions
- [ ] Match closed issues/merged PRs to browser + editor evidence
- [ ] Distinguish **worked on** vs **shipped**

---

## Part 4 — Output document checklist

Save under **`generated work narratives/`**:

- [ ] Filename: `YYYY-MM-DD_HHmm-HHmm.md` (local window) or `work-narrative-YYYY-MM-DD_to_YYYY-MM-DD.md` (multi-day)
- [ ] Full narrative in the file; chat can be a short summary + path

### Required sections

- [ ] **TL;DR / one-paragraph summary** — arc of the period, main focus
- [ ] **Data source & caveats** — snapshot range, event count, what AW cannot see
- [ ] **Phase-by-phase or themed breakdown** (not only app totals)
- [ ] **Accomplishments** with evidence and confidence:
  - **Confirmed** — multiple signals (e.g. issue + commits + merge)
  - **Probable** — one strong signal
  - **Possible** — weak or ambiguous
- [ ] **Stuck moments / friction** — pattern + what it suggests + what you cannot conclude
- [ ] **Gaps and unknowns** — empty days, opaque meetings, passive vs active browser time

### Optional but valuable (beyond typical stats)

- [ ] **Findings** — synthesis (architecture, what was learned, what’s proven vs open)
- [ ] Links to issues/PRs/commits when IDs appear in data
- [ ] Named **patterns across days** (once), not repeated per-day noise

---

## Part 5 — Quality rules (final review)

- [ ] No gap filled with assumption — unknown stated explicitly
- [ ] **“Shipped”** only with commit, closed issue, merge, or deployment evidence in the data
- [ ] **Meetings “about X”** only if the calendar/title says so
- [ ] Duration ≠ productivity or difficulty
- [ ] Personal browsing not reported as work
- [ ] Same cross-day pattern described once as a pattern
- [ ] Window titles ambiguous → uncertainty called out
- [ ] AFK/idle gaps noted; not counted as focused work without context

---

## Quick self-test: stats report vs narrative

| Typical stats report | Near-perfect narrative |
|----------------------|-------------------------|
| Chrome 2h, Cursor 1h | Issue → commits → PR → merge with timestamps |
| 45m Google Meet | 45m Meet; **content unknown** unless notes provided |
| 30m on `SettingsPage.tsx` | UI fix theme; local dev + live env comparison |
| Missing Apr 21–22 | “No AW data; log says day off / watcher off” |
| Total hours by app | Friction: config file 40m + docs loop; confidence on ship |

---

## Priority order (if you only have time for a few habits)

1. Meaningful **git commits** at checkpoints  
2. **Meeting notes** or transcript snippets  
3. **Issues/PRs** with descriptive titles and close/merge  
4. **Daily work log** for gaps and blockers  
5. **Watcher + browser extension** reliability  

See the full rationale and examples in [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md).
