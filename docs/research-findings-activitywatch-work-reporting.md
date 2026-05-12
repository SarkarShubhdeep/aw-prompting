# Research findings: ActivityWatch data for work reporting

This document synthesizes what this repository’s analysis work showed about using **ActivityWatch (AW)** telemetry for **work reporting** and **AI-assisted narratives**: what the signal is good for, where it breaks down, and which lightweight practices or integrations close the largest gaps. It is grounded in the canonical materials in this repo—especially [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md), [`prompts.md`](../prompts.md), and the v3 insights methodology in [`insights/insights-v3-2026-04-14_to_04-28.md`](../insights/insights-v3-2026-04-14_to_04-28.md)—not on external benchmarks.

---

## Executive summary

ActivityWatch produces a **time-ordered record of foreground context**: which application was active, the visible **window title** (and often **URL** for browsers with a web watcher), **duration**, and which **watcher** produced the event. For knowledge work, that is often richer than a stopwatch: editor titles carry **file and project names**; browser tabs can expose **issues, docs, and deployed apps**; AFK data helps separate **active** from **idle** time. Used with discipline, this is enough to support **honest, retrospective work narratives**—stories about *where time went* and *what contexts appeared*—especially when prompts require analysts to separate **evidence** from **guesswork** (see [`prompts.md`](../prompts.md)).

AW is **not** a substitute for **outcome** or **intent** data. It does not reliably answer what shipped, what was decided in meetings, what was blocked in someone’s head, or whether a long browser session was **active testing** versus a **forgotten tab**. In the 14-day window analyzed for this repo’s requirements doc, **six of fourteen days had zero AW data** (about **43%** of days blank), and a long **Google Meet** appeared with **duration but no content**—illustrating two recurring classes of gap: **coverage** and **semantic opacity**. The highest-impact improvements are therefore **orthogonal signals**: **git history with meaningful commits**, **meeting notes or transcripts**, **issues and PRs**, and a **short daily work log**—all of which are cheap compared to the narrative quality they unlock. Cross-referencing AW with git (as in insights v3) turns “probably worked on the tray feature” into “a specific commit landed at a specific time”—when git is available and cited honestly.

---

## What ActivityWatch measures (in snapshot form)

Exports used in this repo follow a snapshot shape described in [`prompts.md`](../prompts.md) (“WHAT THE JSON CONTAINS”):

- **`range`**: time window (start, end, preset such as `14d`).
- **`events`**: ordered activity segments with fields such as **`app`**, **`title`**, **`url`** (browser/web watcher), **`timestamp`**, **`durationSeconds`**, **`watcher`** (`window`, `web`, `afk`, etc.).
- **`summary`**: aggregates (e.g., totals per app/title) over the window.
- **`eventCount`**: number of raw events.

**Watchers** matter: **window** watchers give desktop app titles; **web** watchers add URL-level detail for supported browsers; **afk** captures idle/away. The **quality of work reporting** depends heavily on **which watchers run**, **for how long they run**, and **whether browser extensions are installed** for every browser in regular use—see [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) sections 6 and 7.

---

## Strengths for work reporting

These patterns already carry strong signal for narratives and retrospectives (aligned with “What Already Works Well” in [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md)):

| Signal | Why it helps |
|--------|----------------|
| **Editor window titles** (e.g., Cursor, VS Code) | Often encode **filename** and **project folder**, supporting project grouping and multi-day “same file” patterns. |
| **Terminal titles** with **working directory** | Tie shell sessions to a **repo path** when the shell is configured to show it. |
| **Cursor Agents plan filenames** in titles | One of the few ways **agent planning intent** surfaces in passive telemetry—**descriptive plan names** improve downstream reports. |
| **Window + Chrome web watcher** together | Useful split between **in-editor** work and **browser** work when Chrome URLs are present. |
| **Conventional commits** (when paired with git) | Commit prefixes and clear messages make **outcome summarization** far easier when git is cross-referenced. |

[`prompts.md`](../prompts.md) encodes an analyst workflow that turns this raw data into defensible narratives: parse the range, extract **strong signals** (editors, URLs, terminals, calls), build a **per-day picture**, flag **stuck moments** as *observations not diagnoses*, list **gaps and unknowns**, and only then write the story—with explicit rules against claiming **shipped** work or **meeting topics** without evidence.

---

## Hard limits and blind spots

The following limits are **structural** or **commonly observed** in this repo’s materials; they should be assumed unless extra evidence is supplied.

1. **Meetings**: AW may show **app, duration, and sometimes title**—not discussion content. Example referenced in-repo: a **~68-minute Google Meet** on Apr 14 is visible in activity data while content remains unknown ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §2; [`insights/insights-v3-2026-04-14_to_04-28.md`](../insights/insights-v3-2026-04-14_to_04-28.md)).

2. **Shipping and completion**: Time in a file **does not** prove delivery, quality, or merge status. [`prompts.md`](../prompts.md) instructs analysts to reserve “shipped” for **explicit** signals (e.g., closed issue, deployment evidence, commit messages when available).

3. **Passive vs active browser time**: Long duration on a URL can be **reading, testing, demoing, or a background tab** ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §10).

4. **Coverage / watcher outages**: In the analyzed 14-day window, **six days had zero data** (~**43%** blank days); **Apr 21–22** had **no AW data and no commits**, leaving the reason **unknowable** without a human note ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §§5–6).

5. **Browser inequality**: Example from requirements: **Arc** appeared with **window-level** titles while **Chrome** had **richer URL-level** web watcher events ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §7).

6. **Issues without bodies from AW**: Tab titles may show boards or “new issue” flows—not full issue text, acceptance criteria, or resolution ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §3).

7. **PR absence**: For the same 14-day snapshot, **zero GitHub Pull Request tabs** were observed; “shipped” had to lean on **commit timestamps** instead ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §4).

8. **Design tools**: Example: **Figma** titles named files but did not carry full design content or day-level attribution in the way narratives might want ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §9).

9. **IDE limits**: Window titles do not show **branch**, **diff content**, or **test pass/fail** ([`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) §8).

10. **Off-device and private content**: Work on other devices is invisible; messaging/email apps may appear without readable content ([`prompts.md`](../prompts.md) STEP 5).

---

## Improvements that close the gaps (prioritized)

[`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) orders practices by **impact on AI-generated narratives**. The table below is reproduced from that document’s summary (same columns and intent).

| Practice | Gap it fills | Effort |
|----------|----------------|--------|
| Meaningful commit messages | What shipped, when, and why | Low |
| Meeting transcription | Content of all calls | Low (tool-assisted) |
| Structured ticket management | Work intent and resolution | Low |
| Pull requests | Shipping checkpoints, review activity | Low |
| Daily work log | Unexplained gaps, decisions, blockers | Low |
| Watcher reliability check | Missing days | Very low |
| Browser extension in all browsers | URL-level detail in Arc, Firefox | Very low |
| Descriptive Figma file names | Design session attribution | Very low |
| Deployed app event logging | Testing vs passive viewing | Medium |
| Work update video transcripts | First-person narrative | Medium |

**Framing:** AW answers **“what was on screen, for how long?”** The practices above answer **“what happened in the work system?”** (version control, collaboration, delivery, intent). Work reporting that matters for teams almost always needs **both**.

---

## Multi-source workflow: AW as corroboration, not oracle

The v3 insights document for **Apr 14–28, 2026** states an explicit methodology: **ActivityWatch snapshot × codebase cross-reference**, with a named source snapshot (**8,091 events**, **9 active days** in that file’s header) and **four** named codebases ([`insights/insights-v3-2026-04-14_to_04-28.md`](../insights/insights-v3-2026-04-14_to_04-28.md)). Each phase pairs **“what the activity data shows”** with **“what the codebase confirms”**, which is the pattern we recommend generalizing:

- Use AW to reconstruct **context switches, focus stretches, and tool usage**.
- Use **git**, **issues**, and **CI** artifacts to anchor **outcomes and timestamps** when those repos or systems are in scope and available to the analyst.
- Use **meeting notes** or **transcripts** where AW only shows a **call shell**.

When git or tickets are **not** in the evidence bundle, the narrative should **narrow claims** accordingly—this is a feature, not a failure, of honest reporting.

---

## Responsible use

- **Avoid over-claiming**: AW-based reports should label **inference** (“consistent with”, “likely”) versus **direct reads** from titles and URLs.
- **Manager-facing use**: Activity data is sensitive and easy to misread; combine with **outcome** signals and **conversation**, not raw duration scoreboards.
- **Privacy**: Window titles and URLs may contain **secrets, customer names, tokens in query strings, or health/financial sites**. Treat snapshots like **credentials**: minimize retention, scrub before sharing, and prefer **local** LLM processing when policy requires it.

---

## References (in this repository)

| File | Role |
|------|------|
| [`prompts.md`](../prompts.md) | Snapshot schema orientation, analyst steps, narrative rules, specialized prompts. |
| [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md) | Gap-driven requirements, summary table, “what already works well.” |
| [`insights/insights-v3-2026-04-14_to_04-28.md`](../insights/insights-v3-2026-04-14_to_04-28.md) | Worked example of AW + git cross-reference and phased narrative. |
| [`insights/insights-v2-2026-04-14_to_04-28.md`](../insights/insights-v2-2026-04-14_to_04-28.md), [`insights/activity-analysis-2026-04-14_to_04-28.md`](../insights/activity-analysis-2026-04-14_to_04-28.md) | Earlier iterations on the same rough window—useful for how conclusions tightened over passes. |
| [`generated work narratives/`](../generated%20work%20narratives/) | Example **output** narratives from prompts applied to snapshots (filenames encode date ranges or windows). |
| [`snapshot-jsons/`](../snapshot-jsons/) | Example **input** exports for analysis. |
| [`.cursor/AGENTS.md`](../.cursor/AGENTS.md) | Maintainer-facing principles for working in this repo. |

---

*This findings report is a synthesis for publication alongside the repo. For day-to-day analysis instructions, prefer [`prompts.md`](../prompts.md); for actionable hygiene lists, prefer [`requirements-for-ai-aw-reporting.md`](../requirements-for-ai-aw-reporting.md).*
