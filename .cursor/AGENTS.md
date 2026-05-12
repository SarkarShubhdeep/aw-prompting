# Agent instructions — aw-prompting

Use this file together with `.cursor/rules/` when working in this repository.

## Purpose

This project supports **ActivityWatch → AI** workflows: analyzing exported snapshots, producing insights, and drafting **work narratives** aligned with `prompts.md`.

## Authoritative docs

| Resource | Use it for |
|----------|------------|
| `prompts.md` | Prompt templates and analysis steps for snapshot JSON |
| `requirements-for-ai-aw-reporting.md` | Known AW limitations and how to improve traceability (commits, meetings, issues, PRs) |
| `snapshot-jsons/` | Raw AW exports for a time range |
| `insights/` | Derived analyses for a period |
| `generated work narratives/` | Final narrative markdown outputs |

## Operating principles

1. **Treat snapshot JSON and pasted excerpts as evidence.** Do not fabricate commits, merges, meeting outcomes, or issue states unless they appear in user-provided material or linked artifacts.
2. **Separate inference from fact.** Label interpretations ("likely", "consistent with") vs direct readings from `events`, `summary`, and window titles.
3. **Follow `prompts.md` structure** for full narratives: understand range → extract signals → acknowledge gaps → synthesize a coherent story without overstating certainty.
4. **Time-window recaps** (“last hour”, date ranges): write a new markdown file under `generated work narratives/` per `.cursor/rules/activitywatch-prompting.mdc`; avoid duplicating the same range unless updating an existing narrative for that window.

## Scope discipline

- Change only files and sections relevant to the task.
- Do not delete or rewrite large portions of generated narratives unless requested; incremental edits preserve review history.

## Repo hygiene

- Snapshot and narrative filenames often include date ranges — preserve that pattern when adding new outputs alongside existing folders.
