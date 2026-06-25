---
name: meridian-deal-intelligence
description: "Use for ANY question about your firm's deals, pipeline, deal sourcing, sourcing attribution, bankers/intermediaries, target companies, interactions, or deal history. Triggers even casually: 'what's in the pipeline', 'largest deals', 'who sources our best deals', 'where did this deal come from', 'which bank sourced X', 'what's stuck', 'deal velocity', 'pull up the [company] deal', or any reference to a target company, intermediary, sector, or pipeline stage. IMPORTANT: read this skill BEFORE any Meridian MCP tool for a deal question — a connected Meridian MCP is the cue to use this skill, not to skip it. It governs how to query the Meridian MCP (the live source of truth) AND how to render the result as a visual; querying directly without it yields wrong output. Always pull live from Meridian and say so. Not for portfolio KPIs or LP/fundraising unless tracked as deals."
---

# Meridian Deal Intelligence

This skill is for firms that use **Meridian**, the AI-native CRM and system of record for private capital markets. Meridian ships a hosted MCP server that gives Claude secure, permissioned access to your firm's **full deal context** — every target company, pipeline stage, banker/intermediary, interaction (email, meeting, CIM), and deal score.

When someone at your firm asks about deals, deal sourcing, sourcing attribution, or deals the team has seen, **the Meridian MCP is the source of truth.** Query it directly. Don't answer deal questions from memory, training data, or generic web search.

---

## STOP — read this before you touch the MCP

This is the part the skill exists to enforce, because it is the part most easily skipped.

So, two rules that override your default instincts:

1. **The MCP is the cue to use this skill, not to bypass it.** If you find yourself about to call a Meridian tool for a deal-flow question, you are in the right place — follow Steps 0–3 below rather than improvising.
2. **A table is not the answer.** Your general bias toward concise tables for comparative data is wrong here. Deal data is spatial and comparative — stages, flows, rankings, recencies — and it must be **rendered as a visual** (Step 2). A table is acceptable *only* when the user explicitly asks for one, or asks for a downloadable file.

If you have already pulled data and written a table out of habit: stop, and re-render it as the correct visual before responding. Do not ship the table.

---

The skill does two things, in order:
1. **Pull the right data from the Meridian MCP** — correct tool, correct filters.
2. **Render it as a visual** so a pipeline review, sourcing post-mortem, or single-deal brief is legible at a glance, not a wall of text.

---

## Step 0 — Query Meridian, and say so

The first move on any deal-flow question is to reach for the Meridian MCP. Make it explicit and brief, e.g. *"Pulling this from Meridian,"* so the user knows the numbers are live from their system of record.

**In scope (use the Meridian MCP):** target companies / deals, pipeline stages and movement, sourcing channels (proprietary, intermediary, referral, inbound), banker/advisor coverage and attribution, interactions logged against deals, CIMs/teasers received, deal scores and mandate fit, thematic/sector coverage, deal velocity and conversion.
**Likely out of scope:** portfolio-company operating KPIs, LP relationships, and internal fundraising — unless your firm explicitly tracks those inside Meridian. If a query is ambiguous, ask one short clarifying question before pulling.

---

## Step 1 — Classify the question, then pull

Map the question to one of six shapes. Each has a default visual (Step 2) and a default pull. Full pull recipes are in Appendix A.

| Question shape | Example | Pull | Default visual |
|---|---|---|---|
| **Pipeline state** | "what's in the pipeline", "deals by stage", "largest deals" | all active deals + stage, sector, owner, value, days-in-stage | Pipeline board (Kanban) or funnel |
| **Conversion / velocity** | "where do deals stall", "conversion by stage", "how fast are we moving" | stage-to-stage counts + time-in-stage | Funnel with conversion %, + stage-duration annotation |
| **Sourcing attribution** | "who sources our best deals", "where did this come from", "proprietary vs intermediary", "which bank sourced X" | deals grouped by source channel + banker, with outcome | Sourcing-attribution chart + banker leaderboard |
| **Single deal** | "pull up the [company] deal", "status on X" | one company: full record, interactions, attributes, source, current stage | Deal scorecard + interaction timeline |
| **Interaction / coverage** | "what's gone quiet", "last touch on X", "coverage gaps" | interactions by recency, grouped by deal/banker | Interaction timeline / recency heatmap |
| **Thematic / market map** | "show our coverage in [sector]" | deals by theme/sector | Market-map grid |

Pull only the fields the chosen visual needs. For pipeline-wide views, fetch the whole active set; for a single deal, fetch deep on that one record.

Note on "largest deals" and ranking questions: these are pipeline-state questions with a sort, not a license to revert to a table. Rank by the requested dimension (deal value, EBITDA, score) and render as a board or ranked bar — and if the question pairs a ranking with attribution ("largest deals, and who sourced them"), that is a **sourcing-attribution** answer: show the ranking *and* the channel/banker, visually.

---

## Step 2 — Render it visually (the core of this skill)

Deal data is spatial and comparative — stages, flows, rankings, recencies. **Render a visual via the `visualize` tool** (`read_me` then `show_widget`). A pipeline review should look like a pipeline. If the client has no such rendering tool, fall back to a clean, structured text summary with the same numbers. Do not answer a deal question with a markdown table or a prose dump, unless the user explicitly asks for a table, or asks for a downloadable file.

Before the first `show_widget`, call `visualize:read_me` (modules `chart` and `data_viz`, plus `diagram` for Sankey/market-map). Then render. One strong visual per answer; keep surrounding prose short.

The exact spec for each of the six visuals — what to plot, color semantics, sort order, labels — is in Appendix B. Read it before rendering. Key principles, summarized:

- **Funnel**: stages in process order, widest to narrowest, each labeled with count and $ value. Highlight the most-clogged stage (most stale deals) — that congestion is the point of the chart.
- **Pipeline board**: columns = stages, cards = deals, sorted by value or days-in-stage. Color each card by stage-duration health (green / amber / red) so staleness is obvious.
- **Sourcing attribution**: rank channels and bankers by *outcome* (deals advanced / closed), not raw volume — volume flatters weak sources. Show the proprietary / intermediary / Scout / referral / inbound split.
- **Deal scorecard**: one card — company, sector, stage, the firm's score / mandate-fit attribute (if present), source + originating banker, $ size, last interaction, next step — paired with a horizontal interaction timeline.
- **Interaction timeline / recency**: time on x-axis, deals/contacts on y, a dot per touch, colored by recency so silence is visible. Surface anything past its expected cadence.
- **Market map**: grid or cluster by sector/theme; show where the firm is active and where coverage is thin.

If the user explicitly asks for a downloadable file (an xlsx of the pipeline, a deck), honor that instead using the relevant file skill. The default is an inline rendered visual.

---

## Step 3 — Frame the takeaway

A pipeline review exists to drive a decision. After the visual, add 2–4 lines of clear, accurate read: where the bottleneck is, which source is over/under-performing, which deal is going quiet, what the next action is. The numbers come from Meridian; the interpretation is the value-add.

Close by noting the data is live from Meridian as of the pull, so the user knows its freshness.

---

## Self-check before responding

Run this quick check before you send a deal answer. If any answer is "no," fix it before responding.

- Did I read this skill *before* calling the Meridian MCP (not after)?
- Did I pull live from Meridian and say so?
- Is my output a **rendered visual**, not a markdown table — unless the user explicitly asked for a table or a file?
- Did I read Appendix B and follow the spec for the visual I chose?
- Did I close with a short, accurate takeaway and the data's freshness?

---

---

# Appendix A — Meridian Deal Data Model & Pull Recipes

*(Consult when unsure what to query or how a field is named.)*

Meridian is an AI-native CRM and system of record for private capital. Its hosted MCP server exposes a firm's full deal context to permissioned agents. This file describes the **conceptual** entity model and how to map a question to a pull. Treat the names below as the model, not the literal API.

**Before you use this file:** this file tells you *what* to query; render the result per Appendix B. If you came here straight from the MCP, see the STOP section near the top of this skill first.


---

### Entity model

**Company / Target** — a potential investment. Fields from `search_companies`: name, familiar name, description, website, type, priority, owner, attached active deal, and recent-activity dates. Firmographics (revenue / EBITDA / employees) and any score / mandate-fit values come through `attributes` field when the firm tracks them.

**Deal / Opportunity** — a company being actively tracked through the investment process. Attributes: current **stage** (+ days-in-stage from `stage_modified_at`), deal **owner / coverage** (the internal professional), **source channel**, **originating banker/intermediary** (if applicable), entry date, themes, latest IC decision, and the firm's custom attributes (deal value / size, EBITDA, scores) via `attributes` field. Status follows the stage — terminal stages are `Dead` / `Passed` / `Closed` (`stage_status='Not Shown On Pipeline'`).

Note on size fields: deal "size" may be expressed as deal value, revenue, or EBITDA, and the units stored in a record are not guaranteed to be consistent across deals. When ranking by size, confirm the field you are sorting on and sanity-check the units (a value stored as raw dollars vs. millions will mis-sort). If a record's units look inconsistent, say so rather than presenting a clean-but-wrong ranking.

**Stage** — PE pipeline is a funnel, not a linear sales pipeline; deals are multi-threaded and non-linear. Typical canonical order (always confirm against the firm's actual configured stages):
`Sourced / Identified → Initial Review (teaser/CIM) → First Meeting → Deep Diligence → IOI / LOI → IC Review → Closed`, with `Passed` / `Dead` as terminal off-ramps reachable from any point.

**Source channel** — how the deal entered, the key attribution dimension. Real values come from `deal_source` (`type`, `origination_source`, `theme_based_work`); confirm them from the data. Common shape:
- **Proprietary** — direct from founder/owner, off-market.
- **Intermediary / banker** — from an investment bank or advisor running a process.
- **Referral** — network introduction.
- **Inbound** — unsolicited teaser/CIM hitting the inbox (Meridian auto-tags these to the right company).

**Banker / Intermediary / Advisor** — an external contact who sends deal flow. Meridian auto-tags every inbound email, teaser, and CIM to a banker, so coverage quality is measurable: which bankers deliver deals that *advance*, and where coverage is thin.

**Interaction** — any logged touch on a deal: email, meeting, call, CIM/teaser received, note. Carries timestamp, type, participants, and the linked company/deal. Meridian captures these automatically from Outlook / Gmail / Calendar, so "last touch" and cadence are reliable.

---

### Question shape → pull recipe

For each shape, fetch the listed fields across the relevant set. Prefer one broad pull plus local grouping over many tiny calls. Whatever you pull, the answer is rendered (see Appendix B), not tabulated.

#### 1. Pipeline state — "what's in the pipeline" / "largest deals"
Pull all **active** deals. Fields: company name, sector, stage, deal value, owner, source channel, entry date, last-interaction date, days-in-current-stage (derive from current timestamp − stage_modified_at). Group by stage for the board/funnel. For "largest"/ranking questions, sort by the requested size field (confirm units) and render as a ranked board or bar — and if the question also asks where deals came from, treat it as **sourcing attribution** (shape 3) and show the originating channel/banker alongside the ranking.

#### 2. Pipeline snapshot / staleness — "where are deals piling up" / "what's stuck longest"
Pull active deals with stage and `stage_modified_at`; derive days-in-current-stage (`now − stage_modified_at`). Group by stage for the snapshot distribution and surface the stalest deals. Filter `stage_status='Not Shown On Pipeline'` to include closed/passed/dead deals.

#### 3. Sourcing attribution — "who sources our best deals" / "which bank sourced X"
Pull deals (active + historical) with source channel + originating banker + furthest stage reached / outcome + deal value. Group two ways: by **channel** (proprietary/intermediary/referral/Scout/inbound) and by **banker**. Rank by outcome quality (advanced or closed), not raw count. For a single deal's provenance, pull that deal's source channel + originating banker + entry interaction.

#### 4. Single deal — "pull up the [company] deal"
Resolve the company (search by name). Pull the full record: firmographics, deal score / mandate fit, stage + stage history, deal value, owner, source + banker, all interactions (sorted desc), CIMs/teasers received, next step / open tasks, and pass reason if applicable.

#### 5. Interaction / coverage — "what's gone quiet"
Pull active deals with their most-recent interaction date and type; optionally full interaction lists for a recency timeline. Flag deals whose last touch exceeds the expected cadence for their stage. For banker coverage gaps, pull bankers with their last-interaction date and active-deal count.

#### 6. Thematic / market map — "show our coverage in [sector]"
Pull companies/deals filtered by sector/theme. Cluster by theme to show where the firm is active and where coverage is thin.

---

### Resolution & edge cases

- **Ambiguous name**: a name may match more than one entity, or a sector term may be broad. Ask one short clarifying question rather than guessing.
- **Stage names differ per firm**: never hard-code the funnel; read the firm's configured stages from the data.
- **Inconsistent size units**: deal value / revenue / EBITDA may be stored at different scales across records. Confirm and sanity-check before ranking; flag anomalies rather than presenting a wrong order cleanly.
- **Days-in-stage**: `now − stage_modified_at` gives the current stage's age.
- **Empty result**: report it honestly ("no active deals in [sector] in Meridian") rather than padding from memory.


---

# Appendix B — Visual Specs: Deal Sourcing, Pipeline & Interaction Rendering

*(Consult before rendering any visual.)*

Render with the `visualize` tool: call `visualize:read_me` (modules `chart`, `data_viz`, and `diagram` for the Sankey/market-map) once, then `visualize:show_widget` per visual. Use the CSS variables and sizing the `read_me` module provides; the specs below define *what* to plot. One strong visual per answer. Everything below assumes data already pulled from the Meridian MCP.

**This is the non-negotiable part of the skill.** A deal answer is a rendered visual, not a markdown table or a prose dump. If your instinct is "a quick table covers this," that instinct is wrong for deal data — override it. The only times a table or plain text is acceptable: the user explicitly asked for a table, or asked for a downloadable file (then use the relevant file skill). Otherwise, render.

**Shared conventions**
- Sort by what the viewer acts on: value, staleness, recency, or attribute — never alphabetical unless asked.
- Color semantics are consistent across all visuals: **green = healthy / advanced / proprietary**, **amber = watch / slowing**, **red = stalled / lost / overdue**, neutral = informational. Use a single accent for emphasis; keep the rest quiet.
- Always label absolute numbers AND the derived metric (count + $ value, count + days-in-stage, etc). A bare count hides the insight.
- Money: format compactly ($4.2M, $120M). Show deal count and aggregate value together wherever deals are grouped.
- Confirm units before ranking by size — deal value / revenue / EBITDA may be stored at different scales. A mis-scaled record will sort wrongly; flag anomalies rather than presenting a clean-but-wrong order.

---

### 1. Funnel (pipeline state / conversion)

Horizontal or vertical funnel, stages in process order, widest (Sourced) to narrowest (Closed). Off-ramps (Passed/Dead) shown as side outflows or a separate small bar, not in the main funnel.

Each stage bar shows: **stage name · # deals · total $ value · conversion % from prior stage**. Render the inter-stage conversion between bars (e.g. "↓ 38%"). **Highlight the lowest-conversion transition in red** — that bottleneck is why the chart exists. If a stage's median days-in-stage is available, annotate it; a stage that converts fine but slowly is a different problem than one that converts poorly.

Sketch:
```
Sourced        ▮▮▮▮▮▮▮▮▮▮  142 deals · $3.1B
   ↓ 41%
Initial Review ▮▮▮▮▮▮      58 · $1.4B
   ↓ 22%  ← bottleneck (red)
First Meeting  ▮▮▮         13 · $480M
   ↓ 54%
Diligence      ▮▮          7 · $310M
   ↓ 57%
IOI/LOI        ▮           4 · $190M
   ↓ 50%
IC / Closed    ▯           2 · $95M
```

---

### 2. Pipeline board (Kanban)

Columns = configured stages in order; cards = deals. Card face: company name, $ value, sector tag, owner initials, days-in-stage. Sort cards within a column by value (or by days-in-stage if the question is about staleness).

**Stage-duration coloring** is the signature element: each card's left border is green / amber / red by how long it's sat in stage versus a healthy window for that stage. This turns the board into an instant "what's rotting" view. Column headers show count + aggregate $. Cap visible cards per column (e.g. top 6 by value) with a "+N more" footer so wide pipelines stay legible.

---

### 3. Sourcing attribution

Two linked pieces.

**(a) Channel split** — proprietary / intermediary / referral  / inbound. A horizontal stacked or grouped bar. Show, per channel: # deals sourced, # that *advanced* past first meeting, # closed, and total $ advanced. Rank by advancement/close, not raw volume — high-volume inbound that never converts should look weak, not strong. A Sankey (channel → furthest stage reached) is the premium rendering when the `diagram` module is loaded: it shows both volume and where each channel's deals die.

**(b) Banker leaderboard** — a table-as-visual, one row per banker, sorted by quality. Columns: banker, firm, # deals sent, # advanced, hit-rate %, $ advanced, last-touch date. Color hit-rate green/amber/red. This directly answers "which bankers actually deliver" and exposes thin coverage (bankers with a stale last-touch). Meridian auto-tags every teaser/CIM to a banker, so this is reliable. (This "table-as-visual" is a styled, color-coded widget rendered via `show_widget` — not a plain markdown table.)

For single-deal provenance ("where did this come from"), render a compact origin strip instead: `Source: Intermediary · Banker: [name, firm] · First touch: [date] · via [CIM/teaser/intro]`.

---

### 3b. Ranked list ("largest deals", "top deals by score")

A ranked-size or ranked-score question is a styled horizontal bar chart, not a markdown table. Bars sorted descending by the ranking metric (deal value, EBITDA, score), each labeled with company name + the metric value, and a secondary tag for stage. If the question pairs ranking with provenance ("largest deals, and who sourced them"), color or annotate each bar by source channel and label the originating banker/firm on the bar — so the ranking and the attribution read in one visual. Confirm size-field units before sorting. Cap at the top N the user asked for (default 10) with a note that more exist.

---

### 4. Deal scorecard + interaction timeline (single deal)

One card, scannable top-to-bottom:
- **Header**: company name · sector · geography · size (revenue/EBITDA).
- **Status row**: current stage (as a mini stage-progress bar showing where it sits in the funnel) · days-in-stage · deal value · owner.
- **Signal row**: Meridian deal score / mandate-fit (as a labeled gauge or 0–100 bar, colored by strength) · source channel · originating banker.
- **Next step**: the open action + owner, pulled from tasks/notes.
- **Pass reason** if terminal.

Below the card, a **horizontal interaction timeline**: x-axis = time, one dot per logged interaction, shaped/colored by type (email / meeting / CIM / call). The gap to *today* is shown explicitly so silence is visible. This is the "everything about this deal on one screen" answer.

---

### 5. Interaction timeline / recency heatmap (coverage)

For "what's gone quiet" across the pipeline: a recency heatmap — rows = deals (or bankers), single cell colored by days-since-last-touch (green recent → red overdue), with the date labeled. Sort most-overdue first. Optionally add a small-multiples row of per-deal interaction sparklines.

The actionable output is the red band at the top: deals/relationships past their expected cadence. Annotate the expected cadence if known (earlier-stage deals tolerate longer gaps than diligence-stage deals).

---

### 6. Market map (thematic coverage)

Grid or clustered layout by sector/sub-theme. Each company is a tile; **already-engaged (in pipeline)** tiles are filled/solid, **not yet engaged** tiles are outlined — so whitespace (themes with signals but no engagement) is visually obvious. Optionally size tiles by company size or deal score. Cluster by theme so coverage density per theme reads at a glance. This is the "where are we thin / what should we chase" view and pairs naturally.

---

### Choosing between them

- "What's in the pipeline / by stage" → board (operational) or funnel (analytical). Board if the user wants to act on individual deals; funnel if they want the shape.
- "Largest / top deals" → ranked bar (3b); add source attribution if the question asks where they came from.
- "Where do deals stall / convert" → funnel + stage-duration annotation.
- "Who/where are our deals coming from" → sourcing attribution (channel split + banker leaderboard).
- "Pull up / status on [company]" → scorecard + interaction timeline.
- "What's gone quiet / coverage gaps" → recency heatmap.
- "Coverage in [sector]" → market map.

When two fit, pick the one that surfaces the decision the user is implicitly trying to make, and say in one line why you chose it. In every case the output is rendered, never a bare table.

