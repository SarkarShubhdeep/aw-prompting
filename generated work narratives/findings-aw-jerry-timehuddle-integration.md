# Findings — ActivityWatch × Jerry × TimeHuddle integration

*Synthesized from this repo’s insights (Apr 14–28 build phase), `requirements-for-ai-aw-reporting.md`, `docs/research-findings-activitywatch-work-reporting.md`, and ActivityWatch signals through late May 2026. AW alone cannot read Google Doc or Gemini chat bodies — those sections infer intent from tab titles and artifact filenames only.*

---

## What “the integration” refers to (two layers)

1. **Data pipeline (built Apr 14–28)** — Get ActivityWatch snapshot JSON off the laptop, into a hosted app, viewable in a UI with auth and persistence. Codebases: `activitywork-runtime`, `@sarkarshubh/activitywork-sdk`, `aw-gateway`, `TimeHuddlePlaceholder`.

2. **Work-reporting research (Apr 27 – May)** — Use that same AW signal (plus git/issues/meetings) to produce **honest AI work narratives** for Team Jerry. Codebase: `aw-prompting`, plus `aw-mcp` for live assistant access.

3. **Production track (May 25+)** — Org issue **“ActivityWatch integration · TimeHarbor”** on the TimeHarbor GitHub project (`mieweb/timeharbor-old#65`), Team Intern Document edits, and a **“Bulk Injecting ActivityWatch Data”** Gemini thread — planning how AW data lands in the real TimeHuddle/TimeHarbor product, not just the placeholder.

---

## Technical findings — the pipeline works end-to-end (placeholder era)

Cross-referencing AW window titles with git in [`insights/insights-v3-2026-04-14_to_04-28.md`](../insights/insights-v3-2026-04-14_to_04-28.md) established:

### Architecture that shipped (Apr 14–27)

| Layer | Finding |
|-------|---------|
| **Local collection** | `aw-gateway` reads AW buckets, builds snapshot JSON (`GET /api/snapshot`), can `POST /api/push` to a configured import URL. Stateless — no DB on the gateway. |
| **Transport** | Snapshots POST to **`/api/activitywork/import`** on the hosted app. Runtime resolves default target URL (`timehuddle-import-url.ts`) so default deploy can be zero-config. |
| **Validation** | `@sarkarshubh/activitywork-sdk` (`0.2.0-beta.0` on npm) exposes `validateSnapshotPayload` / `SNAPSHOT_RANGE_IDS` for server-side checks before accept. |
| **Auth** | Per-user **push tokens** (Bearer), hashed in Mongo; optional shared secret for migration. App gated behind email/password login (Apr 23). |
| **Persistence** | Imports stored in **`ActivityWorkImports`** (MongoDB) — not in-memory after Apr 27. |
| **UI** | **Pushed Snapshot tab**: `SnapshotView.jsx` shows events table, collapsible payload, “View JSON”; public list shows **pusher email** (`cf122f0`, Apr 27). |
| **Peak proof day** | **Apr 20**: `aw-gateway` + `TimeHuddlePlaceholder` + `npm run dev` in both terminals; commit `feat(import): SDK-free receive + Pushed Snapshot tab`. The 91-minute gateway browser session was **push → receive → display** testing, not passive reading. |

### What you learned building it

- **Snapshot JSON is the right interchange format** — same shape `prompts.md` expects (`range`, `events`, `summary`, `eventCount`), reused by gateway, SDK, import handler, and later `aw-mcp`.
- **Gateway should stay dumb** — read AW, filter, push; auth and storage belong on the receiving app.
- **Multi-tenant needs explicit design early** — you wrote `docs/plan-multitenant-activitywork-import.md` before persisting imports; push tokens + owner email attribution were the chosen model.
- **Unsigned macOS tray is acceptable for intern/demo** — runtime tray shipped Apr 14; code signing documented as follow-on (`signing-macos.md`), not a blocker for the integration story.

### Still open on the technical side (from v3)

- **Deploy evidence** — Render host assumed; no deploy logs in AW/git snapshot.
- **Production TimeHuddle (`mieweb/timehuddle`)** — placeholder pipeline proven; org issue #65 on **timeharbor-old** suggests next step is wiring into the real product backlog, not more placeholder work alone.
- **`gateway-panel.tsx` refactor** — in progress at Apr 28 snapshot time.

---

## Reporting findings — what AW can and cannot do for Jerry narratives

Your **`requirements-for-ai-aw-reporting.md`** and **`docs/research-findings-activitywatch-work-reporting.md`** are the canonical write-ups. Headline findings:

### AW is strong for *context*, weak for *outcomes*

| AW gives you | AW does **not** give you |
|--------------|---------------------------|
| Foreground app, window title, URL, duration, watcher type | Meeting discussion content |
| Cursor filenames + project folder (excellent for “what file”) | Branch, diff, test pass/fail |
| GitHub **tab titles** (issue/PR names) | Issue bodies, PR review threads, merge status (unless you also supply git/GitHub API) |
| Agent **plan filenames** ( rare intent signal) | Whether work shipped or was abandoned |
| AFK / idle separation | Work on another device, phone calls, whiteboard |

### Structural gaps you measured

- **~43% blank days** in the Apr 14–28 window — watcher off, offline, or untracked; indistinguishable without a daily log.
- **Meetings opaque** — e.g. 68-minute Meet Apr 14 before the tray commit; can’t tie call content to decisions.
- **Browser inequality** — Chrome had URL-level web watcher events; Arc often window-title only → weaker signal when research happens in Arc.
- **Long browser duration ≠ active work** — deployed app tabs could be testing, demo, or forgotten background.

### Highest-impact fixes (your ranked list)

1. Meaningful **commit messages** (git was the single best AW supplement in v3).
2. **Meeting transcription** or 3–5 bullet post-meeting notes.
3. Descriptive **issues/PRs** with close/merge as accomplishment markers.
4. Lightweight **daily work log** for gap days and decisions.
5. **Watcher reliability** + browser extensions in every browser you use.

### Methodology finding

**AW × git cross-reference** (insights v3) turns vague narratives into defensible ones — but only when git is in scope and cited honestly. Without it, prompts must say “worked on” not “shipped.”

---

## May 2026 — Jerry / TimeHarbor planning thread (AW-visible only)

ActivityWatch shows **organizational** work on the integration, less new placeholder coding:

| When | Signal | Likely meaning |
|------|--------|----------------|
| **May 25–27** | Long alternation between **Team Intern Document (Jerry)** and **TimeHarbor** settings/timesheet URLs | Documenting integration approach for the team while inspecting real product settings surfaces. |
| **May 27** | GitHub project tab **“ActivityWatch integration · TimeHarbor”** (`timeharbor-old#65`) + **Backlog · TimeHarbor** | Formal backlog item for production integration — parallel to placeholder work already done. |
| **May 27** | YouTube **“jerry short 2026 05 26”** next to intern doc / issue tab | Possible status video for team; **transcript not in AW** (matches your own requirement #11). |
| **May 29** | Gmail **“MIE Time Tracking Deployment & Team Jerry Overview”** | Deployment/overview comms — content not in AW. |
| **May 31 – Jun 1** | Gemini **“Bulk Injecting ActivityWatch Data”** + AW web UI (**timeline**, **buckets**, **summary by category**) + intern doc tab | Experimenting with **bulk/historical AW ingest** and inspecting bucket shape — likely prep for production import or narrative pipeline, not captured in chat text here. |
| **Ongoing** | `aw-prompting` + **`aw-mcp`** (`get_snapshot`, `get_events`, `list_buckets`) | Assistants can query **live** AW instead of hand-pasting JSON — closes the “export friction” part of the integration for reporting. |

### Naming finding (from May 14 narrative v1)

- **`TimeHuddle`** in Cursor / `mieweb/timehuddle` = product repo you ship.
- **`TimeHarbor`** in browser titles while URL is `timehuddle.os.mieweb.org` = **label mismatch** on the company time-tracking UI, not a separate codebase. Read window titles carefully in future AW pulls.

---

## Bottom line — your findings in plain language

1. **You proved the hard part locally**: AW snapshots can flow through a gateway, validate via SDK, authenticate with per-user tokens, persist in Mongo, and render in a UI — tested hard on Apr 20 and finished email attribution Apr 27.

2. **You learned AW is necessary but not sufficient for Jerry reporting**: the integration’s *product value* for the internship is as much about **honest narrative prompts + git/meeting/issue hygiene** as about moving JSON.

3. **May work shifted from build to adopt**: GitHub issue #65, intern doc, deployment email, and Gemini bulk-inject research point at **getting AW data into real TimeHarbor/TimeHuddle**, while `aw-mcp` reduces friction for AI-assisted recaps.

4. **What AW still can’t answer without you**: intern doc section text, Gemini conclusions, meeting/email body, and whether #65 or bulk inject is **done** vs **in progress**.

---

## If you want this tightened further

Reply with: (a) status of **timeharbor-old#65**, (b) whether bulk inject targets **production DB** or **reporting only**, and (c) a paste or link to the relevant **Team Intern Document** section — AW can’t read that doc from tab titles alone.
