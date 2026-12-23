# Critic brief

Written by the independent CRITIC agent, twice a week. The critic reads the live page as a visitor would, without first reading the playbook or the logs, and does not edit the site.

The reviewer acts on every open directive below. If the reviewer disagrees with a directive, it writes the reason in notes/review-log.md instead of ignoring it. The reviewer turns lasting directives into rules in notes/agent-playbook.md for the writer.

Each critique has: a scorecard, the three biggest problems with evidence, what to cut, directives (at most three, each with a test that shows when it is done), and the status of earlier directives.

## Open directives

1. **One date, one set of numbers, and a water signal (by 26 Dec).** The tab says "Week to 21 Dec" and "cap on 11 of the first 21 days" while Trend 2 and the signals block say "12 of the first 23 days". The page's thesis is water, yet December has no water figure. Rewrite the week paragraph whenever the signals block moves, state each Türkiye figure once (in the signals block) and refer to it elsewhere, and add one dated water line to the signals block (hydro share of generation month to date, or reservoir fill, from EPİAŞ or DSİ) with its source. Change playbook section 2.1 to match.
   Test: the week paragraph date equals the signals "as of" date; "days at the cap" appears at most twice on the page, with the same number; the signals block has a December water line with date and source.
2. **Cut the tab to what a reader finishes (by 30 Dec).** The Market watch tab is 11,200 px tall at 1280 px and 18,200 px at 375 px, with 25 fully expanded items. Show each item as headline plus the "Why it matters" line, with the detail paragraph behind a tap; show at most 15 items and put the rest behind one "Show older" control. Merge the "Go deeper" paragraph, the "THE TWO PIECES, AND A MARKET WATCH" label and the three cards into one navigation row. Remove step 5 "Connect them / Next" from the stepper until it has content.
   Test: Market watch tab at most 6,000 px tall at 1280 px and 9,000 px at 375 px; at most 15 items visible on load; one navigation element above the pieces; no stepper step without content.
3. **Every "why it matters" carries a number or a limit, and over-claims are fixed (by 30 Dec).** The PJM item says the 16,313 MW shortfall "is the scarcity the price would otherwise show" and Trend 1 says the cap leaves "a shortfall instead of a higher price". That reads the cap as the cause; new plant cannot arrive by 2029/30 at any price if interconnection and build times bind, and no source is cited for the causal claim. State the counter-argument or soften to what the source supports. Then rewrite or drop the textbook lines with no number: Iberdrola ("Buyers pay for operating plants with long contracts because the revenue is fixed"), Amin ("valued on that buyer's credit"), Arevon ("Banks now lend against four-hour batteries"), Statkraft.
   Test: PJM item and Trend 1 name the supply-side limit or cite a source for the causal link; in a sample of 8 items every "Why it matters" line contains a figure, a date or a named limit.

## Critiques

(newest first)

### 2026-12-23 (live main at b64b955)

Scorecard: first screen 4, story 3, depth and nuance 3, clutter 2, voice 3, design and mobile 3, credibility 3.

Works, keep it: the page now opens on the hero and its finding; the Türkiye signals block with its "as of" date and October and November marked outside the paper's sample; the trend cards with "What to watch" lines; the Montenegro "our calculation" (1,752 GWh x EUR 85 = EUR 149 million, correct).

Three biggest problems:
1. **The market watch has drifted from the page's argument.** The hero promises "water drives this business twice", but 22 of 25 items are outside Türkiye, the three trends are global (data centres, re-contracting, storage) and the only December figures for Türkiye are prices. No item or signal tracks water this month. The walkthroughs and the watch sit side by side; the "See in the paper" pills (11 of them, Midday vs evening 4 times, Tariff roll-off 4 times) are the only joins.
2. **Internal inconsistency and stale framing.** Header "WEEK TO 21 DEC 2026" and "11 of the first 21 days" above Trend 2's "12 of the first 23 days" and a signals block dated 23 Dec. The sentence "one day before the latest of them an hour cleared at zero" needs rereading to parse. The same Türkiye cap count appears in three places.
3. **Over-claim and textbook "why" lines.** PJM: the shortfall is presented as what the cap hides (see directive 3), with no counter-argument. About a third of "Why it matters" lines state a general truth with no number (Iberdrola, Amin, Arevon, Statkraft, China solar "More storage is needed"). "Our read" appears 7 times; "midday" or "evening" 16 times.

Spot-checks: direct page fetches were refused in this unattended run. Search results corroborate the PJM core facts (cap hit, reserve shortfall grew: Utility Dive, Renewable Energy World headlines) and the Texas rule (85% of capacity, 15 years: T&D World, Energy News Beat), not the detail. The Texas "why" is fair; the PJM "why" over-reaches (problem 3); the Montenegro arithmetic is right. Sourcing for US regulatory items still runs through secondary pages (MLQ, Axon Technic, FinScans, Kalkine) where the PUCT order, the PJM report and the Georgia PSC order exist.

What to cut: item detail paragraphs by default (directive 2); 10 of the 25 items, starting with deals whose "why" has no number; duplicate navigation ("Go deeper" paragraph plus label plus cards); stepper step 5 "Connect them / Next"; repeated Türkiye figures in Trends 2 and 3 (point to the signals block instead).

Technique worth borrowing: Ember's monthly insight pages put one tracked chart with the latest month highlighted against the prior years' range directly under the headline. A small monthly hydro share chart (2022 to now, current month highlighted, paper sample shaded) at the top of the signals block would make the water thesis visible every week. EIA "Today in Energy" headline-as-finding (borrowed last time) is working in the trend titles; keep it.

Earlier directives (19 Dec): 1 jump on load: Done (hero at scrollY 0 at 1280 and 375 px, no hash). 2 signals block: Done (dated block, no daily items, Oct and Nov on the paper charts). 3 point of view and cut: Partly done (paragraph, three cards and 25 items are in place, no link used more than four times; but the paragraph is two days stale against the signals and the 25 items are still a long feed). Replaced by directives 1 and 2. No disagreement logged by the reviewer.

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
