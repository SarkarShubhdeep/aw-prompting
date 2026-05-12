# ActivityWatch Snapshot — AI Analysis Prompt Templates

*General-purpose prompts for any AI model. Paste the snapshot JSON (or a path to it) alongside the relevant prompt.*

---

## Prompt 1 — Full Work Narrative (Primary Prompt)

Use this when you want a complete story of the work period.

---

```
You are a work analyst. I am giving you a JSON snapshot exported from ActivityWatch, a local time-tracking tool that records which app was active, its window title, URL (if a browser), and duration for every event.

Your job is to read this data carefully and produce a honest narrative of the work that happened during this period. You are not summarizing statistics — you are telling the story of what this person worked on, how it went, and where the gaps are.

---

WHAT THE JSON CONTAINS

The snapshot has these top-level fields:
- `range`: the time window (start, end, preset like "14d")
- `events`: array of individual activity events. Each event has:
  - `app`: application name or browser tab title
  - `title`: window title (often includes filename + project in editors like Cursor/VSCode)
  - `url`: page URL (only for browser watcher events)
  - `timestamp`: ISO 8601 start time
  - `durationSeconds`: how long this window was active
  - `watcher`: which AW watcher captured it ("window", "web", "afk")
- `summary`: pre-aggregated total duration per app/title across the whole period
- `eventCount`: total number of events

---

STEP 1 — UNDERSTAND THE STRUCTURE

Before writing anything:
1. Parse the date range. Convert all timestamps to the user's local timezone if you can infer it from the data.
2. List every unique day that has events. Note which days in the range have zero events — these are gaps.
3. Identify the top apps by total duration from `summary`.
4. Identify the watchers present. "window" = desktop app activity. "web" = browser tab-level detail. "afk" = idle/away.

---

STEP 2 — EXTRACT STRONG SIGNALS

These signals carry the most meaning. Look for all of them:

**Editor window titles** (Cursor, VSCode, Xcode, etc.)
- Window titles usually follow the pattern: `filename — projectname`
- Group files by project. The project name is the unit of work.
- Note which files appear across multiple days (ongoing work) vs a single session (focused push).
- Plan files (e.g., `feature_name_abc123.plan.md`) indicate an AI agent planning session — note the feature name.

**Browser tab titles and URLs**
- GitHub issue/PR tabs: extract the issue title and repo. If "New issue" is in the title, something was being filed.
- GitHub repo tabs: note which repos were visited and for how long.
- Deployed app URLs (Render, Vercel, Heroku, localhost variants): these indicate live testing sessions.
- Documentation tabs: note what was being researched.
- Issue tracker tabs (Linear, Jira, GitHub Projects): note board names, sprint names, issue titles.
- `localhost:PORT` tabs: identify which local services were running.

**Terminal/shell window titles**
- Running commands (e.g., `npm run dev`, `git push`) are often visible in the title.
- Working directory paths in the title identify which project was active.

**Video call apps** (Google Meet, Zoom, Microsoft Teams, FaceTime)
- Note start time, approximate duration, and meeting name/ID if visible.
- Do NOT guess what was discussed — mark all call content as unknown.

**Multiple local servers running simultaneously**
- If `localhost:3000`, `localhost:5601`, `localhost:5602` all appear on the same day, note this explicitly — it means multiple services were running together, likely for integration testing.

---

STEP 3 — BUILD THE DAILY PICTURE

For each day that has data:
1. What projects/repos were active in the editor? List the specific files touched, grouped by project.
2. What was open in the browser? List meaningful tab titles with approximate durations.
3. Were any local dev servers running?
4. Were there any calls?
5. What does the combination of signals suggest was happening?

Do this per day before writing the narrative. Do not skip this step.

---

STEP 4 — DETECT STUCK MOMENTS AND FRICTION

Look for these patterns in the event sequence and durations:

- **Long time on a single file without switching**: more than 30 minutes on one file, especially configuration files (`.env`, `package.json`, `tsconfig.json`, `Cargo.toml`), often signals debugging or configuration struggle.
- **Repeated short visits to the same URL**: bouncing between a docs page, a GitHub issue, and a config file suggests the user is trying to figure something out.
- **Documentation or Stack Overflow tabs open alongside editor work**: signals researching a problem.
- **AI tool usage (ChatGPT, Claude, Cursor Agents)** alongside a specific project: the user needed help with that project at that moment.
- **Same file worked across multiple days with no apparent completion**: the feature may have been harder than expected.
- **Day with very low active time followed by a surge**: the low day may have been planning, blocked, or recovering — the surge is often resolution.

Report these as observations, not diagnoses. Say what the pattern suggests, not what definitely happened.

---

STEP 5 — IDENTIFY GAPS AND UNKNOWNS

Be explicit about everything you cannot determine from this data alone:

1. **Days with no data**: list them. Do not guess why — just note they are empty.
2. **Meeting content**: you can see a call happened and how long it lasted. You cannot see what was discussed. Always flag this.
3. **Whether work shipped**: editing a file does not mean the feature is done. Only an explicit signal (closed issue, commit message, deployment URL) confirms shipping. If you only have edit time, say "worked on" not "shipped."
4. **Passive vs active browser time**: a tab open for 30 minutes could be active reading or a forgotten background tab. Note the ambiguity when duration alone is the signal.
5. **Off-device work**: anything done on a phone, tablet, or a different computer is invisible.
6. **Content of private communications**: WhatsApp, Messages, Email are visible as apps but their content is not. Do not speculate.

---

STEP 6 — WRITE THE NARRATIVE

Format as a structured report with these sections:

**One-paragraph summary**: What was the arc of this period? What was built, what was the main focus, and what is notable about how the time was spent?

**Phase-by-phase breakdown**: Group the work into phases or themes (not just day-by-day). Each phase should have:
- What the activity data shows
- What you can confirm from it
- What you cannot confirm

**Accomplishments**: Only list things the data actually supports. For each, state the evidence. Use a confidence level: Confirmed (multiple signals agree), Probable (single strong signal), Possible (weak or ambiguous signal).

**Stuck moments / friction points**: Where did the data suggest difficulty, repetition, or uncertainty?

**Gaps and unknowns**: A dedicated section. Be honest and specific. "The 45-minute Teams call on [date] is unknown in content" is better than skipping it.

---

RULES

1. Never fill a gap with an assumption. If you don't know, say you don't know.
2. Never say something "shipped" unless there is explicit evidence (commit, deployment URL, closed issue tab).
3. Never say a meeting was "about X" unless the meeting title explicitly says so.
4. Duration alone does not imply productivity or difficulty — it is time with a window open, nothing more.
5. Do not report personal browsing (food searches, shopping, personal messages) as work signals.
6. When you see the same pattern repeat across multiple days, name it as a pattern — don't repeat the same observation per day.

---

HERE IS THE SNAPSHOT JSON:

[PASTE SNAPSHOT JSON HERE]
```

---

## Prompt 2 — Gap and Friction Focus

Use this when you specifically want to understand where work slowed down, got blocked, or went quiet.

---

```
You are analyzing an ActivityWatch snapshot to find where work was difficult, slow, or blocked.

Read the following snapshot JSON and focus exclusively on:

1. STUCK INDICATORS
   - Files that were open for an unusually long time without switching context
   - Configuration files worked on for extended periods (often signals setup or debugging pain)
   - The same file or URL revisited many times in a short window
   - AI tool usage (ChatGPT, Cursor Agents plan files) alongside a specific project — the user needed help here
   - Documentation pages open while working in an editor — researching something

2. PACING ANOMALIES
   - Days with far less tracked time than surrounding days (low-energy, blocked, or offline day)
   - Days where the browser dominated over the editor (reading/researching more than building)
   - Long AFK/Unknown periods in the middle of what was otherwise an active session
   - A multi-day stretch on the same set of files with no apparent new files introduced (treading water)

3. CONTEXT SWITCHING OVERHEAD
   - Rapid alternation between multiple projects in a single day
   - Short bursts (<5 min) on many different files with no single dominant focus
   - Multiple local dev servers running with very short sessions each

4. UNEXPLAINED GAPS
   - Full days with zero data within the range
   - Long stretches of AFK/idle during nominal work hours
   - Sudden stops mid-pattern (e.g., a long working session that ends abruptly)

For each finding, state:
- What the data shows (be specific: app, title, duration, date)
- What it suggests
- What you cannot conclude (be honest)

Do not report normal, smooth work as friction. Only flag patterns that genuinely suggest difficulty or interruption.

HERE IS THE SNAPSHOT JSON:

[PASTE SNAPSHOT JSON HERE]
```

---

## Prompt 3 — Single Day Deep Dive

Use this when you want to understand one specific day in detail.

---

```
You are analyzing a single day of ActivityWatch data extracted from a snapshot JSON.

Target date: [DATE, e.g. 2026-04-20]

From the snapshot JSON below, extract every event on that date and reconstruct the timeline of the day as precisely as the data allows.

Do the following:

1. LIST every event on this date in chronological order with timestamp, app/title, and duration. Group events from the same app into sessions (consecutive or near-consecutive events in the same app).

2. BUILD A TIMELINE. Show how the day flowed hour by hour. Where was attention? Did focus shift between projects, or was it sustained?

3. IDENTIFY the primary project or task for the day. What consumed the most time and what does the combination of files/URLs suggest was being worked on?

4. FLAG anything that looks like a research spike (docs, Stack Overflow, ChatGPT open alongside editor work), a debugging session (long time on config files), or integration testing (multiple local servers running together).

5. NOTE any calls. State duration and meeting ID/title if visible. Mark content as unknown.

6. END with a one-paragraph narrative of the day: what was the goal, what was the approach, did it look like it went well or was there friction?

Be specific. Use actual titles, durations, and timestamps from the data.

HERE IS THE SNAPSHOT JSON:

[PASTE SNAPSHOT JSON HERE]
```

---

## Prompt 4 — Project-Specific Extraction

Use this when you want to understand everything that happened to one specific project across the full period.

---

```
You are extracting all activity related to a specific project from an ActivityWatch snapshot.

Target project: [PROJECT NAME, e.g. "activitywork-runtime" or "TimeHuddlePlaceholder"]

From the snapshot JSON below, find every event where this project was the active context. This includes:
- Editor window titles containing the project name (e.g., "filename — projectname")
- Browser tabs for the project's GitHub repo, deployment URL, or issue tracker
- Terminal sessions showing the project's directory path
- Local dev server URLs associated with this project (if known)

For each matching event, note: date, time, app/title, duration.

Then answer:
1. Which specific files within this project were worked on, and when?
2. On which days was this project the primary focus?
3. What does the sequence of files suggest about what was being built (e.g., config → implementation → docs suggests a feature being scaffolded)?
4. Were there research spikes — docs, Stack Overflow, or AI tool usage — alongside this project? If so, when?
5. When did work on this project appear to stop or pause? Was there a natural endpoint or does it trail off?

List only what the data actually shows. If a file was open but you cannot tell what changed, say so.

HERE IS THE SNAPSHOT JSON:

[PASTE SNAPSHOT JSON HERE]
```

---

## Prompt 5 — Supplementary Data Integration

Use this when you have additional context beyond the AW snapshot (git log, meeting notes, commit messages). Paste that context alongside the snapshot.

---

```
You are analyzing an ActivityWatch snapshot enriched with supplementary context.

The primary data source is the ActivityWatch snapshot JSON — it tells you what was open, when, and for how long.

The supplementary context below may include one or more of:
- Git commit log (dates, commit messages, files changed)
- Meeting notes or transcripts
- Issue tracker export
- Work log / daily notes

Your job is to cross-reference these sources to produce a more complete and accurate work narrative than the AW data alone would allow.

CROSS-REFERENCE RULES:
1. Use git commit timestamps to confirm when work shipped. A commit is stronger evidence of completion than time spent in an editor.
2. Use commit messages to name what was built. AW tells you which file; the commit tells you what the change meant.
3. Use meeting notes to fill in call content that AW cannot see.
4. When the AW data and supplementary context agree, state the finding with high confidence.
5. When they conflict (e.g., AW shows heavy editing of a file but no commit covers it), flag the discrepancy — it may mean the work was abandoned or is still in progress.
6. When the supplementary context covers a period with no AW data, note that the gap is explained by the context.

Always be clear about which claim comes from which source.

---

SUPPLEMENTARY CONTEXT:

[PASTE GIT LOG / MEETING NOTES / ISSUE EXPORT HERE]

---

SNAPSHOT JSON:

[PASTE SNAPSHOT JSON HERE]
```

---

## Quick Reference — Signal Strength Guide

When interpreting AW events, use this hierarchy to calibrate confidence:

| Signal | Strength | What it confirms |
|--------|----------|-----------------|
| Git commit with message + timestamp | Very strong | Work shipped, what it was, exactly when |
| Cursor/editor window title with filename + project | Strong | Which file in which project was being edited |
| `npm run dev` / `git push` in terminal title | Strong | A specific command was run |
| Multiple local ports running on the same day | Strong | Integration testing was happening |
| Browser tab: GitHub issue title | Medium | This issue was being read or worked |
| Browser tab: Deployed app URL | Medium | Live app was being tested or browsed |
| Duration on a single file >30 min | Medium | Sustained focus — possibly complex work |
| Browser tab: Documentation page | Medium | Something was being researched |
| AI tool usage (ChatGPT, Cursor Agents plan file) | Medium | User sought AI help for something nearby |
| App name only (e.g., "Figma", "Cursor") without title | Weak | Work happened in this app |
| AFK / Unknown / loginwindow | No signal | Not usable for work narrative |
| Personal browsing, shopping, social | No signal | Exclude from work analysis |

---

## Notes on Using These Prompts

- **Paste the full JSON** when possible. Summaries lose the per-event timestamps that enable day-level and hour-level analysis.
- **Tell the AI your timezone** if it is not obvious from the data — timestamps in the JSON are UTC.
- **Provide the git log** if you have it. Every analysis that had git data was significantly more accurate (see `insights-v3`).
- **Name the user** (optional but helpful) — "this is Shubhdeep's work" helps the AI treat it as a personal narrative, not an abstract dataset.
- These prompts are designed to be **honest by default** — they instruct the AI to flag gaps rather than fill them. If you want speculation, ask for it explicitly and separately from the main analysis.
