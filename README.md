# aw-prompting

**ActivityWatch → honest AI work narratives.** This repository holds prompt templates, reporting requirements, sample snapshot exports, layered insights, and generated markdown narratives derived from local ActivityWatch telemetry. The goal is not to auto-generate performance scores, but to support **defensible recaps** of where time and attention went—while being explicit about what the data cannot prove.

## Who this is for

- **Individual contributors** who want structured retrospectives from their own AW exports.
- **Teams or leads** exploring lightweight reporting *without* replacing conversation, git history, or issue trackers.
- **Builders** wiring “export snapshot → LLM analysis” pipelines who need a documented, evidence-first pattern.

## Repository map

| Path | Purpose |
|------|--------|
| [`prompts.md`](prompts.md) | Canonical **prompt templates** and analyst steps for snapshot JSON (full narrative, gap/friction focus, and related variants). |
| [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md) | **Limits of AW-only inference** and ranked **practices** (git, meetings, issues, PRs, logs, watchers) that improve downstream narratives. |
| [`docs/research-findings-activitywatch-work-reporting.md`](docs/research-findings-activitywatch-work-reporting.md) | **Synthesized research findings**: how AW supports work reporting, structural gaps, and improvements—intended for readers new to the repo. |
| [`snapshot-jsons/`](snapshot-jsons/) | Example **raw AW exports** for a bounded time range. |
| Additional `snapshot-*.json` / `aw-live-*.json` at repo root | Other example exports used in recent analyses (see filenames for time hints). |
| [`insights/`](insights/) | **Derived analyses** for specific windows (e.g. v2, v3, activity-analysis markdown). |
| [`generated work narratives/`](generated%20work%20narratives/) | **Output** narratives produced by applying the prompts to snapshots. |
| [`.cursor/rules/`](.cursor/rules/) · [`.cursor/AGENTS.md`](.cursor/AGENTS.md) | **Cursor / agent** guidance for contributors working inside this repo (optional for GitHub-only readers). |

## Quick start

1. **Export** an ActivityWatch snapshot for the window you care about (this repo’s prompts assume JSON with `range`, `events`, `summary`, and `eventCount` as described in [`prompts.md`](prompts.md)).
2. Open the relevant block in [`prompts.md`](prompts.md) (for example **Prompt 1 — Full Work Narrative**).
3. Paste the JSON where indicated and run the prompt in your LLM environment of choice.
4. Read [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md) alongside the model output to **calibrate claims** (what AW can vs cannot show).
5. For the consolidated “so what” on work reporting and gaps, read [**Research findings**](docs/research-findings-activitywatch-work-reporting.md).

Upstream tool: [ActivityWatch](https://activitywatch.net/) (local, open-source time tracking). **Everything below assumes ActivityWatch is installed, running, and recording**—that is the base product that actually tracks work; companion tools only read or forward what ActivityWatch already stores.

## Related tooling (integrates with ActivityWatch)

These projects sit **on top of** ActivityWatch: they do not replace window/web/AFK watchers. Use them when you want smoother export, push, or assistant access to the same snapshot-shaped data this repo’s prompts expect.

| Project | Link | What it adds |
|--------|------|----------------|
| **aw-gateway** | [github.com/SarkarShubhdeep/aw-gateway](https://github.com/SarkarShubhdeep/aw-gateway) | Local Next.js app that reads ActivityWatch buckets, builds **snapshot JSON** (`GET /api/snapshot` with presets like `1h` / `3h`), checks **`/api/health`**, and can **`POST /api/push`** to send a snapshot to a configured hosted endpoint—useful when you want a repeatable “collect → push” path instead of ad-hoc exports. |
| **aw-mcp** | [github.com/SarkarShubhdeep/aw-mcp](https://github.com/SarkarShubhdeep/aw-mcp) | **MCP server** for assistants: tools such as listing buckets, fetching raw events, and returning an aggregated **snapshot** so an IDE-bound model can query live activity data against the same ActivityWatch instance. |

Configure and run these **alongside** a healthy ActivityWatch setup (watchers on, browser extensions where needed—see [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md)); otherwise gateways and MCP tools have nothing reliable to read.

## Evidence and honesty rules

When interpreting or generating narratives from this material:

- Treat **snapshot JSON and cited artifacts as evidence**—do not invent git merges, PR discussions, meeting outcomes, or issue states that are not supplied.
- **Separate inference from fact** (“window titles suggest…” vs “the commit message states…”).
- Prefer **“worked on”** unless there is **explicit** shipping evidence (e.g., commits, closed issues, deployment logs) in the evidence bundle.
- Call out **empty days**, **opaque meetings**, and **ambiguous browser time** instead of smoothing them into a false story.

These principles are spelled out for repo contributors in [`.cursor/AGENTS.md`](.cursor/AGENTS.md).

## Privacy and data hygiene

Window titles and URLs can contain **customer names, internal codenames, file paths, tokens, or sensitive sites**. Snapshots are **high-sensitivity** exports. Before pushing to a **public** GitHub repo, scrub or redact JSON; prefer **private** repositories or local-only analysis when in doubt.

## Further reading

- [**Research findings: ActivityWatch data for work reporting**](docs/research-findings-activitywatch-work-reporting.md)
- [**Requirements for AI / AW reporting**](requirements-for-ai-aw-reporting.md)
- [**Prompt templates**](prompts.md)
