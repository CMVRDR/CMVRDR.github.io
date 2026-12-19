# Critic brief

Written by the independent CRITIC agent, twice a week. The critic reads the live page as a visitor would, without first reading the playbook or the logs, and does not edit the site.

The reviewer acts on every open directive below. If the reviewer disagrees with a directive, it writes the reason in notes/review-log.md instead of ignoring it. The reviewer turns lasting directives into rules in notes/agent-playbook.md for the writer.

Each critique has: a scorecard, the three biggest problems with evidence, what to cut, directives (at most three, each with a test that shows when it is done), and the status of earlier directives.

## Open directives

1. **Fix the jump on load (by 21 Dec).** A fresh visit to research.html with no hash lands about 1,400 px down at the Aydem block, so the hero and the five-step story are skipped. Cause: on load, show('aydem') calls history.replaceState with '#aydem' and the browser scrolls to that anchor. Only write the hash when a visitor clicks a tab; open #market or #watch only when the URL already has it.
   Test: fresh load at 1280 px and 375 px shows "From one company to the whole market" at scrollY 0, and the URL has no hash until a tab is clicked.
2. **Turn the Türkiye daily price notes into one Signals block (by 23 Dec).** Five of the 11 price items are daily day-ahead notes (14, 16, 17, 18, 19 Dec) that repeat one template. Replace them with a small dated block: month-to-date day-ahead average, days and hours at the 4,500 TL/MWh cap this month, lowest and highest hour of the latest day, each with source and date. Extend the paper's monthly price chart (it stops at Sep 2026) with each new full month, marked as outside the paper's sample.
   Test: no more than one day-ahead item per week in the list; a Signals block with a visible "as of" date sits above the items; the Oct and Nov 2026 monthly averages appear on the paper chart, marked as new data.
3. **Open the Market watch with a point of view, and cut to fit it (by 26 Dec).** Today the tab is a feed: 40 items from nine days, no summary, and the same three hooks reused (9 links to "Midday vs evening prices", 8 to "Tariff roll-off", 4 to "Discount rate sensitivity"). Add the dated week paragraph and two or three trend cards the playbook already describes, then keep only items that support a card or pass the significance test; move the rest to the log. Link an item to a walkthrough step only when it changes a number or assumption in that step.
   Test: the tab opens with a dated paragraph of at most four sentences and at most three trend cards, each citing at least two items; at most 25 items are visible; no walkthrough link is used more than four times.

## Critiques

(newest first)

### 2026-12-19 (first critique, live main at 734e3a2)

Scorecard: first screen 2 (4 once the jump is fixed), story 3, depth and nuance 3, clutter 2, voice 3, design and mobile 3, credibility 3.

Works, keep it: the hero line "water drives this business twice", the 87 TL/MWh per point of hydro share link between the two pieces, the paper's four stat tiles and its stated limits, and the "So what" boxes.

Three biggest problems:
1. **Visitors never see the first screen.** The page loads scrolled to #aydem (scrollY about 1,400 at 1280 px; same on a 375 px phone). The first thing seen is "Valuing a renewable power producer, plant by plant" and a row of model statistics (27 tabs, ~2,900 formulas), not the finding.
2. **The Market watch does not build the argument.** It has no summary and no trend. Gulf, US and China deal items are tied back to the paper through the same generic hooks, for example Calibrant's batteries "shift some of the evening demand that would otherwise set the market price" and the GCC grid "narrows price gaps between hours and markets" in a region with little wholesale pricing. The reader is left to do the synthesis.
3. **Thin inference in places.** The 18 Dec item says the cheapest hour came at midday at 2,400 TL/MWh, "so in winter solar does little to pull the midday price down": one day cannot carry that claim, and the cheapest hour being at midday cuts the other way. The tile "84% of monthly price moves tracked by hydro share" rests on nine months; say n=9 on the tile, not only in the limits line. Sourcing leans on aggregators (TaiyangNews 7 items, SaudiGulf Projects 5) and secondary summaries (Kalkine for an Entergy release, Cobb County Courier for a Georgia PSC order) where primary sources exist.

Spot-checks: European Energy (Mercom) figures match (EUR 181m, 323 MW, 87 MW / 351 MWh), but the "why" cites a pension-fund stake sale the item text never mentions. Enerji Gunlugu 18 Dec figures match (3,500.82 TL/MWh, +3.29%, lowest 2,400 at 13:00); the inference does not (problem 3). PV Tech CPIA review matches (123.69 GW, -51%, polysilicon -44%, modules +6.2%); the "why" misses the stronger point that new standards from 1 Jan 2027 could remove about 30% of capacity, which is upward pressure on module prices.

What to cut: the five daily price notes (directive 2); the region filter row (six chips for 40 items; region is already shown on each item); the "Value chain:" sub-label; one of the two navigations into the pieces (the "Go deeper" paragraph and the three cards say the same thing); the model's tool statistics (27 tabs, ~2,900 formulas) from the first row of tiles, in favour of a result.

Technique worth borrowing: EIA "Today in Energy" writes each headline as the finding, not the event, and pairs it with one chart; Ember insight pages open with three numbered key takeaways before any detail. Use both for the week paragraph and the trend cards.

Earlier directives: none (first critique).
