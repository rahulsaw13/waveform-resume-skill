---
name: waveform-resume
description: >-
  Turn a résumé into a single self-contained HTML page built as a digital
  timing diagram: the career is drawn as signal lanes (each job, degree, tool,
  and paper is a lane), a scroll-scrubbed playhead sweeps the timeline, a
  sticky mini-diagram tracks it the whole way down, sections clock in on their
  edges and light their own lane, and the publications get a pulse-train
  navigator. Keeps a plain "Read flat" view and prints to a clean one/two-page
  PDF. Use for a creative, interactive, or portfolio-style résumé — especially
  for silicon, hardware, firmware, EE, embedded, or systems roles, or when
  someone asks for a résumé "like a waveform / timing diagram / signal trace".
---

# Waveform Résumé

## What it produces

One `.html` file (published as an Artifact, optionally pushed to a GitHub repo
with Pages) that presents a résumé as a **digital timing diagram**:

- a pinned hero canvas draws the full career waveform; scrolling the 240vh hero
  region scrubs a coral playhead across it with a live
  `t = <Month Year> · active: …` readout
- past the hero, a **sticky mini-diagram** appears and its playhead tracks
  whole-page scroll, with a `<Month Year> ▸ <lane>` chip
- the section in view **lights its own signal lane** in both diagrams
- section kickers carry a small inline-SVG waveform glyph
- panels and their bullets **clock in** on staggered sample edges
- each job draws a **HIGH date-span bar** on the same time axis
- the publications section has a **pulse-train navigator** that scrolls to and
  flashes the matching paper
- section dividers are dashed clock lines

Shared system: deep teal-ocean ground, one coral accent, Bricolage Grotesque /
Hanken Grotesk / IBM Plex Mono, a `Read flat` toggle, a `Save as PDF` button +
`@media print` stylesheet, `prefers-reduced-motion` handling. Only external
resource: Google Fonts.

## Procedure

### 1. Get the content — never invent it
Read the source résumé (PDF via the Read tool, a pasted block, or a link).
Extract into the shape in [`reference/content-schema.md`](reference/content-schema.md).
**Transcribe faithfully** — no employers, dates, degrees, metrics, or links that
are not in the source. If a start/end year needed for a lane is missing, ask.

### 2. Fill `templates/waveform.html`
Copy it. Replace **only content**, never the `<style>`, the `<canvas>`, or the
diagram/scroll logic in `<script>`.

**Markup to edit**
- `<title>`, the HUD `.who` name.
- Hero: `.eyebrow`, `<h1>`, `.tagline`, `.contact`, the two `.cta` buttons.
- Each `<section class="blk" id="…" data-lane="…">`: swap the `.kicker` text
  (keep the `<svg class="sig">` glyph), `<h2>`, paragraphs, `.skill` rows,
  `.job` blocks, `<details class="proj">` items, `.paper` blocks + `#pulsebar`,
  `.erow` rows, `.flatlist` items. Keep the class names.
- Each `.job` keeps a `<div class="span" data-a="<startYear>" data-b="<endYear>">`
  (decimal years) — the per-job HIGH bar.
- Footer links.

**Script data to edit** (this is what makes it a *waveform* of THIS person)
- `T0` / `T1` — timeline bounds (a bit before the earliest date, a bit past today).
- `LANES` — one entry per lane, top to bottom. Types:
  - a clock lane: `{name:'clk', kind:'clock'}` (decorative, keep it)
  - a span lane: `{name:'AMD', spans:[[2024.45, T1]], ongoing:true}` — `ongoing`
    draws an arrowhead instead of a falling edge
  - a pulse lane: `{name:'research', kind:'pulse', at:[2020.5, 2023.9, …]}` —
    one pulse per publication year
  - **tools/outputs as their own lanes** — e.g. `pipeline`, `Grafana`,
    `Power BI`, `Selenium` — HIGH across the job span in which they were used.
    Names in the `sub` map in `drawDiagram` render dimmer; add names there if you
    want that treatment.
- `MINI` — the subset of lane names shown in the sticky mini-diagram (keep it to
  ~6–8 readable ones: the jobs, degrees, research, and one or two signature
  tools).
- `data-lane="<lane name>"` on each `<section>` — must exactly match a `LANES`
  name; it is the lane that lights when that section is in view.
- `#pulsebar` buttons — one per publication, `data-i` = index into the
  `#papers .paper` list (newest paper is index 0).

### 3. Verify
- Loads with **no console errors**.
- Every `data-lane` matches a `LANES` name; every `#pulsebar` `data-i` maps to a
  real paper.
- `Read flat` shows every section as a plain, complete document.
- `Save as PDF` / print → clean B/W 1–2 pages, accordions open, canvas / mini /
  span bars / pulsebar hidden.
- Narrow width: the mini-strip and per-job bars still read; no horizontal scroll.
- Re-read every line against the source résumé.

### 4. Deliver
Publish as an Artifact (favicon 📟). Offer a GitHub repo + Pages. Tell the
person: *toggle **Read flat** for a plain view; **Save as PDF** for a print
copy.*

## Rules

- Content is sacred: verbatim from the source, nothing added.
- Touch content and the small `LANES` / `MINI` / `T0` / `T1` / `data-lane` /
  `#pulsebar` data only. The rest of `<style>` and `<script>` is fixed.
- Self-contained — inline everything; only Google Fonts may be linked.
- Keep `Read flat`, the print stylesheet, and `prefers-reduced-motion` intact.
- One accent hue (coral). `--sky` is for links; there is no second accent.

See [`reference/authoring.md`](reference/authoring.md) for the lane-design
method and worked examples, and [`examples/rahul-saw.html`](examples/rahul-saw.html)
for a finished résumé (11 lanes: clk, B.Tech, M.Tech, research, TCS, Selenium,
AMD, pipeline, Grafana, Power BI, agents).
