# aw-prompting

**ActivityWatch → honest AI work narratives.** This repository holds prompt templates, reporting requirements, sample snapshot exports, layered insights, and generated markdown narratives derived from local ActivityWatch telemetry. The goal is not to auto-generate performance scores, but to support **defensible recaps** of where time and attention went—while being explicit about what the data cannot prove.

## Main deliverable — perfect narrative checklist

After many agent-assisted passes on snapshots, sample narratives, and [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md), the consolidated outcome is:

**→ [`docs/checklist-perfect-work-narrative.md`](docs/checklist-perfect-work-narrative.md)**

Use this as the **primary runbook** when you want a narrative that goes beyond hours and timelines—one with shipping evidence, friction signals, honest gaps, and confidence levels. It bundles:

- What to **collect** before running an agent (AW snapshot, git, meetings, issues/PRs, work log, watcher hygiene)
- What to **feed** the agent in one request
- **Analysis steps** aligned with [`prompts.md`](prompts.md)
- **Output sections** and a **quality review** before you treat the narrative as done

[`prompts.md`](prompts.md) and [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md) remain the deep references; the checklist is the practical distillation of that work.

## Who this is for

- **Individual contributors** who want structured retrospectives from their own AW exports.
- **Teams or leads** exploring lightweight reporting *without* replacing conversation, git history, or issue trackers.
- **Builders** wiring “export snapshot → LLM analysis” pipelines who need a documented, evidence-first pattern.

## Repository map

| Path | Purpose |
|------|--------|
| [`prompts.md`](prompts.md) | Canonical **prompt templates** and analyst steps for snapshot JSON (full narrative, gap/friction focus, and related variants). |
| [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md) | **Limits of AW-only inference** and ranked **practices** (git, meetings, issues, PRs, logs, watchers) that improve downstream narratives. |
| [`docs/checklist-perfect-work-narrative.md`](docs/checklist-perfect-work-narrative.md) | **Actionable checklist** for data prep, agent analysis steps, output sections, and quality review before/after generating a narrative. |
| [`docs/research-findings-activitywatch-work-reporting.md`](docs/research-findings-activitywatch-work-reporting.md) | **Synthesized research findings**: how AW supports work reporting, structural gaps, and improvements—intended for readers new to the repo. |
| [`snapshot-jsons/`](snapshot-jsons/) | Example **raw AW exports** for a bounded time range. |
| Additional `snapshot-*.json` / `aw-live-*.json` at repo root | Other example exports used in recent analyses (see filenames for time hints). |
| [`insights/`](insights/) | **Derived analyses** for specific windows (e.g. v2, v3, activity-analysis markdown). |
| [`generated work narratives/`](generated%20work%20narratives/) | **Output** narratives produced by applying the prompts to snapshots. |
| [`.cursor/rules/`](.cursor/rules/) · [`.cursor/AGENTS.md`](.cursor/AGENTS.md) | **Cursor / agent** guidance for contributors working inside this repo (optional for GitHub-only readers). |

## Quick start

1. Open **[`docs/checklist-perfect-work-narrative.md`](docs/checklist-perfect-work-narrative.md)** and tick off data prep for your window.
2. **Export** an ActivityWatch snapshot (`range`, `events`, `summary`, `eventCount` — see [`prompts.md`](prompts.md)).
3. Run **Prompt 1 — Full Work Narrative** from [`prompts.md`](prompts.md) with the snapshot and any git/meeting/log supplements the checklist calls for.
4. Review the draft against **Part 5** of the checklist (honesty rules, “shipped” evidence, gaps).
5. Optional depth: [`requirements-for-ai-aw-reporting.md`](requirements-for-ai-aw-reporting.md) · [**Research findings**](docs/research-findings-activitywatch-work-reporting.md).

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

- **[Checklist for a near-perfect work narrative](docs/checklist-perfect-work-narrative.md)** *(start here)*
- [**Research findings: ActivityWatch data for work reporting**](docs/research-findings-activitywatch-work-reporting.md)
- [**Requirements for AI / AW reporting**](requirements-for-ai-aw-reporting.md)
- [**Prompt templates**](prompts.md)
