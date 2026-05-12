# Requirements for AI Models to Understand Your ActivityWatch Events

*Written after producing three iterations of work insights from a 14-day AW snapshot.*
*The gaps and blind spots encountered directly inform every recommendation here.*

---

## Why This Document Exists

ActivityWatch captures what app you were in, what window title was visible, and for how long. That raw signal is surprisingly rich — file names in Cursor, GitHub issue titles in Chrome tabs, terminal directories — but it has hard limits. After cross-referencing the AW snapshot with four git repos in the v3 analysis, the gaps that remained were consistent and predictable. Most of them are fixable with lightweight practices or integrations.

This document lists what would make an AI-generated work narrative materially better, ordered from highest to lowest impact.

---

## 1. Meaningful Git Commit Messages (Highest Impact)

**The problem:** AW tells you which files you edited and for how long. It does not tell you what the change was, whether it worked, or when it was finished.

**What happened in v3:** The git log was the single most valuable supplement to the AW data. A commit message like `feat(macos): Tauri tray, standalone bundle, launcher, Homebrew template — 51 files changed, 11,825 insertions` answered in one line what two days of AW window titles only hinted at. Commit timestamps also let us say "this shipped at 22:14 on Apr 14" instead of "this was probably worked on Apr 14–15."

**Requirements:**

- Write commit messages that describe **what was built and why**, not just what files changed
- Use conventional commit prefixes (`feat`, `fix`, `docs`, `chore`, `refactor`) — they make AI categorization trivial
- **Commit at meaningful checkpoints**, not just end of day. Multiple small commits with clear messages tell a story; one large commit at 11pm is harder to narrate
- Include ticket/issue references in commit messages when they exist (e.g., `feat(tray): menu UX fixes — closes #42`)
- Avoid messages like "WIP", "updates", "fix stuff" — they are invisible to downstream analysis

**Bonus:** The `Made-with: Cursor` trailer in commits is useful — it lets an AI distinguish human-written commits from AI-assisted ones.

---

## 2. Meeting Transcription (Second Highest Impact)

**The problem:** Meetings are completely opaque in AW. A 68-minute Google Meet on Apr 14 opened the entire work period and its content is entirely unknown. Teams meetings, 1:1s, standups — all blank.

**What was lost:** The longest call in the dataset kicked off the week that produced the Tauri macOS app, the SDK, and the import endpoint. Whether that call informed those decisions, assigned that work, or was unrelated is unknowable.

**Requirements:**

- Use an AI meeting transcription tool (Granola, Fireflies.ai, Otter.ai, Read.ai) and push summaries to a shared or personal note location
- At minimum, push a **brief post-meeting note** (3–5 bullet points: decisions made, work assigned, blockers raised) to a file or doc that the AI snapshot pipeline can read
- If using Google Meet or Teams, enable built-in transcription where available
- Label meeting notes with the date and meeting type so they can be correlated with AW timestamps

**What this unlocks:** An AI can say "the 68-minute call on Apr 14 was a team sync where X was assigned" instead of "there was a 68-minute call of unknown content."

---

## 3. Structured Ticket / Issue Management

**The problem:** AW captures browser tab titles. "Backlog · ActivityWork" tells you the backlog was open. "New issue · Backlog · ActivityWork" tells you an issue was being filed. But the issue title, description, and status are invisible.

**What was lost:** An issue was filed on Apr 15 (14 minutes on "New issue · Backlog · ActivityWork") and the "Experiment: macOS tray + bundled runtime packaging" issue was visited across multiple days — but the issue body, acceptance criteria, and resolution status are not in AW.

**Requirements:**

- Use an issue tracker consistently (GitHub Issues, Linear, Jira) and keep issue titles descriptive
- Close issues when work is done — a closed/merged issue is a confirmed accomplishment, not an inference
- Reference issues in PRs and commit messages — the link between AW time and a ticket becomes traceable
- Keep the issue title as a plain-English description of the goal, not an internal code (e.g., "Add macOS tray app with Homebrew distribution" not "JRRY-142")

**Bonus:** If using GitHub Issues, the AI can correlate browser time on an issue URL with the commit that closes it, giving a start-to-ship timeline.

---

## 4. Pull Requests as Shipping Checkpoints

**The problem:** In the entire 14-day snapshot, zero GitHub Pull Request tabs were observed. All work appears to have been committed directly to main or feature branches without a PR review step.

**What was lost:** PRs would have given the AI: review activity (who reviewed, when), the gap between branch creation and merge (cycle time), and a clear "shipped" moment for each feature. Without them, "shipped" had to be inferred from commit timestamps.

**Requirements:**

- Open PRs for meaningful features, even on solo projects — they create a durable record
- Write PR descriptions that summarize what was built and why (this doubles as an AI-readable summary)
- The merge commit timestamp is a clean "shipped" marker that AW + git can jointly confirm
- If GitHub is in the browser, PR review time shows up as meaningful browser activity vs passive reading

---

## 5. Daily or Per-Session Work Log (Low Friction, High Value)

**The problem:** AW shows what you had open. It does not show what you were thinking, what you were blocked on, or what you decided not to do.

**What was lost:** Apr 21–22 had zero AW data and zero commits. Whether those were planned days off, sick days, or watcher failures is unknowable. A one-line log entry would have resolved this instantly.

**Requirements:**

- Maintain a lightweight daily log — even a single file in the project repo updated daily:
  ```
  ## 2026-04-21
  Day off.

  ## 2026-04-22
  Watcher was off, worked on planning. No code shipped.
  ```
- Push this log somewhere the AI snapshot pipeline can access (same repo, a Notion page, a Google Doc with a known URL)
- At minimum, log: date, what was worked on, what shipped, any blockers
- This single practice would resolve the largest category of gaps in the current analysis

---

## 6. Watcher Reliability and Coverage

**The problem:** 6 out of 14 days had zero data. The AW snapshot is only as good as the watcher's uptime.

**What was lost:** 43% of the days in the window are completely blank. Some are likely weekends (explainable) but two mid-week days (Apr 21–22) are unexplained.

**Requirements:**

- Ensure `aw-watcher-afk` and `aw-watcher-window` start on login (macOS Login Items)
- Consider a lightweight heartbeat check: if no AW event has been recorded in N hours during work hours, send an alert
- Document planned offline days in the work log (see #5) so the AI can distinguish "day off" from "watcher down"
- Check the AW web UI periodically to confirm watchers are running and recording

---

## 7. Browser Watcher Configuration

**The problem:** The snapshot had two browser watchers (`aw-watcher-web-chrome` for Chrome and a separate one for Arc). Events from Arc were captured at the window level (app name + title) but not at the URL/tab level — meaning Arc activity showed up as the window title, not the actual URL.

**What was lost:** Arc browser sessions (e.g., 29.9 minutes on "TimeHuddlePlaceholder") were recorded but without URLs. Chrome sessions had URLs and were richer.

**Requirements:**

- Install the ActivityWatch browser extension in **every browser you use regularly** (Chrome, Arc, Firefox)
- Verify the extension is active and sending events by checking `aw-watcher-web-*` in the AW web UI
- If Arc doesn't support the extension directly, consider routing work research through Chrome for richer URL tracking

---

## 8. Cursor / IDE Project Context

**The problem:** AW captures Cursor window titles (which include filenames). This is already very useful. But it cannot capture which branch you're on, what the actual code change was, or which test passed.

**What worked well:** Cursor window titles like `signing-macos.md — activitywork-runtime` gave clear project context. Cursor Agents plan files (e.g., `timehuddle_activitywork_sdk_5b4d3d47.plan.md`) were visible in titles and named the feature being planned.

**Requirements:**

- Keep project names in folder names consistent with repo names — AW's window title includes the folder/project name, so `activitywork-runtime` in the title directly maps to the git repo
- When using Cursor Agents, keep plan file names descriptive — the plan file name appears in AW and is one of the few ways AI intent is captured
- Terminal window titles that show the current working directory (e.g., `~/Developer/my_project/activitywork/aw-gateway`) add useful context — configure iTerm2/Terminal to show the full path

---

## 9. Design Tool Activity (Figma)

**The problem:** Figma window titles showed "dark portfolio" (47.8 min) and "Jerry flow" (12.1 min) but no day attribution and no content. Design work is invisible to the narrative.

**Requirements:**

- Name Figma files with the project and date (e.g., "Jerry Flow — Auth Apr 2026") so window titles carry more context
- Use Figma's version history comments to document what changed in a session ("Added push token flow, Apr 23")
- Consider a Figma plugin that logs frame/page names — these would appear in browser tab titles if working in the web app
- Export or link key frames to the project documentation at meaningful milestones

---

## 10. Distinguish Local Testing from Passive Viewing

**The problem:** Long sessions on the deployed Render app (59 min on Apr 23, 29.9 min on Apr 24) could be active testing, passive reading, leaving a tab open, or demoing to someone. AW cannot tell the difference.

**Requirements:**

- Add **server-side event logging** to the deployed app for key actions (snapshot pushed, snapshot viewed, token generated). These server logs can be surfaced to the AI pipeline independently of AW
- Use a lightweight analytics tool (Plausible, PostHog) on the deployed app — even just page views with timestamps tell the AI "the deployed app was actively navigated" vs "a tab was left open"
- Note in your work log when you do a deliberate end-to-end test pass (see #5)

---

## 11. Work Update Videos / Screen Recordings

**The problem:** The user recorded YouTube "work update" videos and watched them later (observed in AW: "4/23/2026-Timehuddle update - YouTube", "AW Gateway: Send your ActivityWatch events"). The video content itself is not accessible.

**What this unlocks if fixed:** A work update video transcript is a first-person account of what was built, what worked, and what was hard — exactly what AW cannot capture.

**Requirements:**

- Enable auto-captions on YouTube and export the transcript after upload
- Push the transcript (or a summary) to the same location as the work log
- If recording locally, use a tool with transcription (Loom, Descript, Screen Studio with Whisper integration)
- Even the video title and description, if structured consistently, give the AI useful signal

---

## Summary Table


| Practice                          | Gap It Fills                          | Effort              |
| --------------------------------- | ------------------------------------- | ------------------- |
| Meaningful commit messages        | What shipped, when, and why           | Low                 |
| Meeting transcription             | Content of all calls                  | Low (tool-assisted) |
| Structured ticket management      | Work intent and resolution            | Low                 |
| Pull requests                     | Shipping checkpoints, review activity | Low                 |
| Daily work log                    | Unexplained gaps, decisions, blockers | Low                 |
| Watcher reliability check         | Missing days                          | Very low            |
| Browser extension in all browsers | URL-level detail in Arc, Firefox      | Very low            |
| Descriptive Figma file names      | Design session attribution            | Very low            |
| Deployed app event logging        | Testing vs passive viewing            | Medium              |
| Work update video transcripts     | First-person narrative                | Medium              |


---

## What Already Works Well (Don't Change)

- **Cursor window titles** with filename + project folder are excellent — keep project names consistent with repo names
- **Terminal titles** showing working directory add useful project context
- **Cursor Agents plan file names** are visible in AW and carry feature intent — descriptive names are worth keeping
- `**aw-watcher-window` + `aw-watcher-web-chrome`** together give a good picture of browser vs editor time split
- **Conventional commit messages** with `Made-with: Cursor` trailers are already in practice and should continue

---

*This document is based on the experience of producing `insights-v3-2026-04-14_to_04-28.md` from a 14-day ActivityWatch snapshot cross-referenced with four git repositories. The gaps listed are real gaps encountered in that analysis.*