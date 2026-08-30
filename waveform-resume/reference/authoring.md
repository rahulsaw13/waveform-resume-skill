# Authoring notes

## Content is sacred

Every visible line traces to the source résumé. No invented employers, titles,
dates, degrees, CGPAs, metrics, or links. Tightening a summary sentence for flow
is fine; adding a claim is not. When the template needs a datum the source lacks
(a lane's start/end year, an email), ask the person.

## Designing the lanes

The lane stack is the whole idea — spend your effort here.

**Order, top to bottom:**
1. `clk` — decorative clock, keep it.
2. Education spans (`B.Tech`, `M.Tech`, …), oldest first.
3. `research` — the pulse lane, one pulse per publication year.
4. Job spans, oldest first (`TCS`, `AMD`, …). Current job: `ongoing:true`.
5. Under each job, its **tool / deliverable lanes** (`Selenium` under TCS;
   `pipeline`, `Grafana`, `Power BI`, `agents` under AMD), each HIGH only across
   that job's span.

**Why the tool lanes matter.** A résumé that only shows "TCS 2020–2022, AMD
2024–now" is a two-line chart. Adding `pipeline`, `Grafana`, `Power BI`,
`agents` as their own HIGH signals turns it into a picture of *what shipped* —
and it lines up visually under the job that produced it.

**Dimming.** Names listed in the `sub` map inside `drawDiagram` render in a
quieter teal so the job lane stays dominant and its tools read as sub-signals.
Add tool names there.

**The mini strip.** `MINI` is a *subset* — 6–8 lanes. Include every job and
degree, `research`, and one or two signature tools. Leaving all 11 in makes the
84px strip unreadable.

**`data-lane`.** Each `<section>` names the one lane that should light when it
scrolls into view. It must match a `LANES` `name` exactly (case-sensitive,
spaces included: `data-lane="Power BI"`).

## The shared visual system

- Ground `--bg #050f16`. Text `--ink #eaf5f6`.
- **One** accent: `--coral #ff6b4a` (playhead, AMD lane, pulses, per-job bar,
  section flash). `--sky #8fd3e0` for links and quiet lanes only.
- Type: `Bricolage Grotesque` (display), `Hanken Grotesk` (body),
  `IBM Plex Mono` (labels, lane names, dates) — one Google Fonts `<link>`.
- No second accent, no gradient hero. The diagram is the visual interest.

## Verify before delivering

1. Open it — zero console errors.
2. Every `data-lane` matches a `LANES` name; every `#pulsebar` `data-i` maps to a
   real `.paper`; `MINI` names all exist in `LANES`.
3. Scroll the hero — playhead sweeps, readout years advance, title fades out.
4. Past the hero — mini strip appears, its playhead tracks, the in-view
   section's lane lights in both diagrams.
5. Click **Read flat** — every section is a plain, complete document in order.
6. **Save as PDF** / Ctrl-P — B/W, 1–2 pages, accordions open, canvas / mini /
   span bars / pulsebar gone, links legible.
7. Narrow the window — no horizontal scroll; mini strip and per-job bars still
   read (the strip drops its side chip under 560px).
8. Re-read every line against the source résumé.

## Delivering

Publish as an Artifact, favicon 📟. Offer a GitHub repo + Pages. Tell the
person: *toggle Read flat for a plain view, Save as PDF for a print copy.*
