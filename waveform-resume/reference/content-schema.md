# Content schema

Extract the source résumé into this shape before editing the template. Every
field is copied verbatim from the source — no additions, no rounding up.

```
name:        "Full Name"
headline:    "Role · specialism · specialism"     # the .eyebrow line
location:    "City, State, Country"
phone:       "+CC XXXXX XXXXX"                     # omit if not in source
email:       "user@example.com"
links:                                            # only links present in the source
  - {label: "github.com/handle", href: "https://github.com/handle"}

summary:     "1–3 sentence professional summary, lightly tightened, meaning unchanged."

skills:                                            # groups, in source order
  - {group: "Languages", items: "Python, Java, C++, SQL"}

experience:                                        # most recent first
  - company: "AMD"
    title:   "Silicon Design Engineer II"
    start:   "Jun 2024"   end: "Present"
    start_year: 2024.45   end_year: 2026.6         # decimal years -> lane spans + .job .span bar
    bullets: ["…", "…"]
    tools:   ["Python data pipeline", "Grafana", "Power BI"]   # -> their own HIGH lanes
    projects:                                      # optional nested (accordion)
      - {name: "…", when: "2024–Present", bullets: ["…","…"]}

publications:                                      # -> the 'research' pulse lane + #pulsebar
  - {title: "…", year: 2025, blurb: "…", venue: "Journal / Conference — Vol., Year"}

education:
  - {inst: "NIT Rourkela", detail: "M.Tech, Computer Science", meta: "CGPA 7.88 · 2024",
     start_year: 2022.0, end_year: 2024.45}        # -> its own span lane

extras:                                            # achievements / awards / certs
  - "HackerRank badges — Problem Solving, C++, Python."
```

## Decimal years

`year + (month-1)/12`.  `Jun 2024` → `2024 + 5/12 ≈ 2024.42` (template uses
`2024.45`).  `Present` → the template's `T1`.

Used by the `LANES` spans, each `.job .span` `data-a`/`data-b`, and the
`research` lane's pulse `at:[…]` list — so the hero diagram, the sticky mini
strip, and the per-job bars all sit on one time axis.

## Turning content into lanes

- One **span lane** per job and per degree.
- One **span lane** per signature tool / deliverable, HIGH across the job span it
  belonged to (`pipeline`, `Grafana`, `Power BI`, `Selenium`, …). These make the
  diagram read as *what this person actually produced*, not just where they sat.
- One **pulse lane** (`research`) with a pulse at each publication year.
- Keep the decorative `clk` lane at the top.
- `MINI` = the 6–8 lanes worth showing in the always-visible mini strip.

## Missing data

Ask, don't guess:
- any job / degree without a clear start & end year
- a tool you can't place inside a specific job span
- the contact email (needed for the "Email me" button and footer)
