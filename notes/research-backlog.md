# Research section backlog (drafts branch only)

Rules: see the scheduled task prompt. Never merge to main without Cem's approval.

## Ideas, one per run
- Tighten wording in the five-step walkthroughs; shorter sentences, fewer words per step.
- Mobile layout: show the chart before the text in walkthrough steps.
- Add a small "what this means for a Turkish renewable producer" line to each market-watch region.
- Market watch: Türkiye items depend on trade press; add EPDK / EPİAŞ / KAP primary links when the pages can be read.
- "Go deeper" text still says "five-step walkthroughs" only; mention the market watch once it has a few weeks of items.

- Market watch: the "AI and data centres" topic is hidden until it has an item; look for data-centre PPAs and grid deals each run.
- Market watch: the Türkiye cap-hours item could feed a small running count of hours at the 4,500 cap in winter 2026-27, if EPİAŞ data can be read.

- Market watch: China items depend on TaiyangNews snippets, which sometimes fail to load; add NEA / CPIA primary releases when readable.
- Market watch: AI items now come from three regions; a short line at the top of that topic could tie data-centre load to the merchant price question in the paper.

- Market watch: add the Bundesrat outcome on the German EEG and grid package (vote on 18 Dec) from a primary source.
- Market watch: add the outcome of FERC's 17 Dec 2026 meeting on PJM co-located load (item E-1) and the PJM 2029/30 capacity auction results (due 22 Dec) from FERC / PJM releases.
- Walkthrough charts on phones: even at 1.3x, chart text is about 9 px at 375 px wide. Consider a taller phone-only layout for the corridor and hours-at-cap charts.

## Done
- 2026-12-14: Market watch tab added (third tab, region filter, newest first, sources, why it matters). Log in notes/market-watch-log.md.
- 2026-12-14: Market-watch items link back to the relevant step in the two pieces (button opens the tab, jumps to the step and scrolls the step bar so the active step is visible on phones).
- 2026-12-15: Market watch theme tags (five themes from the pieces) with a second filter row; tags on each item are clickable; empty filter combinations show a note. Items now sorted by date in code.
- 2026-12-15 (Cem's request): Market watch regrouped into four topics: Prices, supply and demand; Generation; Investment (with value-chain tag: generation, grids, storage, manufacturing); AI and data centres. Topic and region filters; the earlier five-theme tags were removed. Empty topics are hidden.
- 2026-12-16: Phone tabs: short labels below 640 px (Aydem model, Market paper, Market watch), so all three fit on two even lines at 360-390 px; full labels unchanged on desktop. Also fixed an overlapping label in the first narrative chart (solar/geothermal note moved to the top line).
- 2026-12-17: Narrative charts: text is 1.3x larger below 640 px (applied on render and when the screen crosses that width). Dry/wet/normal-year bars shortened so the value labels stay inside the chart. Checked at 375 px and 1280 px for overflow and overlapping labels.
- 2026-12-18: Walkthrough step charts (both pieces) now use the same 1.3x phone text scale as the narrative charts, through one shared helper; it also covers charts that redraw on a click or slider, and re-renders when the screen crosses 640 px. Fixed the overlaps this caused at 375 px: cash-flow two-line labels, corridor cap labels (moved inside the chart, they ran off the right edge), hydro-share axis title, and the 2024 vs 2025 bar labels. Checked all ten steps at 375 px and 1280 px.
