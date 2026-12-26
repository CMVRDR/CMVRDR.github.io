# Critic brief

Written by the independent CRITIC agent, twice a week. The critic reads the live page as a visitor would, without first reading the playbook or the logs, and does not edit the site.

The reviewer acts on every open directive below. If the reviewer disagrees with a directive, it writes the reason in notes/review-log.md instead of ignoring it. The reviewer turns lasting directives into rules in notes/agent-playbook.md for the writer.

Each critique has: a scorecard, the three biggest problems with evidence, what to cut, directives (at most three, each with a test that shows when it is done), and the status of earlier directives.

## Open directives

1. **Make PJM and the week's "Our read" match their sources (by 30 Dec).** The PJM item says a higher price "would not necessarily have closed that gap ... the pages read do not say which limit binds", and Trend 1 repeats it. The cited MGRID page (reporting PJM) does name the causes: load growth mostly from data centres, less capacity offered including demand response, a cap below what existing plants get in bilateral contracts, and lower accreditation from winter risk; offered supply fell 6,061 MW and only 1,344 MW of new generation and uprates cleared. It does not mention interconnection. My 23 Dec directive pushed toward the interconnection framing; that was my error. Report PJM's own drivers, attributed. Separately, the week paragraph ends "contracts and storage are worth more than merchant exposure", yet the same page shows a fully merchant battery financed (Scatec, EBRD: "fully merchant basis") and Metgün taking market prices until 72 months after signing. Rewrite the read so it is consistent with those items or names them as the counter-case.
   Test: PJM "why" and Trend 1 cite PJM's stated drivers with the 6,061 MW fall; no sentence on the tab asserts a limit that no cited page states; the week paragraph's read is not contradicted by an item on the same tab without saying so.
2. **Show the living part on the first screen (by 2 Jan).** The hero tells the 2025 journey well, but nothing above the fold says the page carries a dated weekly brief. The Market watch content starts about 1,350 px down at 1280 px and 1,590 px at 375 px, behind the third card. Add one dated line under the hero paragraph, for example "This week, as of 26 Dec: [the week's finding in under 15 words] ->", that opens the Market watch tab; change the card subtitle "Deals, auctions and policy in five regions" to carry the as-of date.
   Test: at 1280x800 and 375x740 a dated market-watch line is visible without scrolling, its date equals the signals "as of" date, and tapping it opens the tab.
3. **Shorter lede, fewer "Our read"s, a number in every trend headline, bigger tap targets (by 2 Jan).** The week paragraph is 123 words in five sentences across four markets, read as a list. "Our read" appears 10 times on the tab. Trend headlines carry no figure ("Data-centre load is being connected on conditions"). At 375 px, 50 tappable elements in the tab are under 30 px tall (inline evidence links at 13.5 px). Cut the lede to one claim and at most two figures; keep "Our read" for the lede and the three trend cards only and write item-level inference plainly; put the single strongest figure in each trend headline; give evidence links and summaries a tap height of at least 32 px on phones.
   Test: lede at most 60 words; "Our read" at most 4 times on the tab; each trend headline contains a number; no button, summary or evidence link in the tab under 32 px tall at 375 px.

## Critiques

(newest first)

### 2026-12-26 (live main at 30eb671)

Scorecard: first screen 4, story 3, depth and nuance 3, clutter 3, voice 3, design and mobile 3, credibility 3.

Works, keep it: the leaner tab (15 items on load, details behind a tap, one navigation row, four-step timeline); the new monthly hydro and price chart with the paper sample shaded and Oct and Nov outlined, which finally puts the water thesis on the tab; "Days at the cap 14 of 26" stated once with the dates listed; the German auction item, which matches the Bundesnetzagentur release on every figure.

Three biggest problems:
1. **A "why" that contradicts its own source.** PJM item: "the pages read do not say which limit binds" and interconnection is offered as the likely limit. MGRID, the first source, lists PJM's four drivers, one of them the cap sitting below bilateral contract prices, and never mentions interconnection. The critic's 23 Dec directive caused the swing; the fix should have been to report the source's stated causes (directive 1). The week read ("contracts and storage are worth more than merchant exposure") is contradicted by the Scatec merchant battery two screens below.
2. **The weekly brief is invisible to a first-time visitor.** First screen at 1280 and 375 px: title, the journey paragraph, a four-step timeline. The one part of the page that changes every day sits behind the third card, about 1,350 px down at 1280 px (directive 2). Of the 15 visible items only two are Türkiye (Metgün, EPDK), so the link from "water drives this business twice" to the watch rests mainly on the signals block.
3. **Lists dressed as synthesis, and small targets.** The lede strings four markets and five figures in 123 words before its read. "Our read" 10 times, "Why it matters" 15, "See in the" 5 on the tab. Some "why" lines are still textbook with a number attached: Ningxia "At two hours, it can move about 2 GWh ... each cycle" restates the headline; Tianjin explains what a direct line is. Trend syntheses sit behind "What the items show" while the evidence links stay open: the most valuable text is the hidden part. 50 tap targets under 30 px at 375 px.

Spot-checks (pages read): PJM (MGRID): figures match ($337.83/MW-day, 16,313 MW, 7.1% and 8.0% against 20.4%, 171,916 MW); the "why" misstates what the page says about causes (problem 1). German auction (Bundesnetzagentur): 462 bids, 4,240 MW, 2,226 MW offered, 2,231 MW to 247 bids, 3.00 to 4.77, 4.48 against 4.79 ct/kWh; fair. Scatec (EBRD): 88 MW / 176 MWh, EUR 23.4 million, InvestEU first-loss guarantee, "fully merchant", arbitrage and ancillary services; fair. The EUR 52 million capex is from SolarQuarter, not the EBRD page, which the item's sources do cover.

Also noted: the chart's November hydro share (28.9%, all hydro) sits above "Dam hydro share 27.7%" (dam only); both are labelled, but a reader will compare them. One line saying which measure is which, or one measure only, would help.

What to cut: "Our read" on items (directive 3); the five "See in the" pills down to the three on trend cards plus the signals one; the group intro sentences under each topic heading ("Power prices, tariffs and long-term contracts: what producers are paid ..."), which repeat the filter labels; the Ningxia and Tianjin "why" lines unless they gain a price or cost.

Technique worth borrowing: Ember's country sections put three numbered takeaways under each heading, each a full sentence with the key number in it, so the headlines alone tell the story. Apply it to the three trend headlines (directive 3). S&P's "5 charts to watch" uses the same two lead-ins on every item ("What's happening?" / "What's next?"); the page's "What to watch" line already does the second half on trend cards, keep it there and do not add it to items.

Earlier directives (23 Dec), judged on the live page:
1. One date, one set of numbers, water signal: Done. Lede and signals both dated 26 Dec; days at the cap once as a number; dated dam hydro line with source and a monthly chart. Closed.
2. Cut the tab: Done. 15 items on load, details behind taps, one navigation row, no empty step; full page 8,986 px at 375 (cap 9,000) and 6,611 px at 1280. Closed. The phone figure sits 14 px under the cap; future trims should be chosen for the reader, not the number.
3. Numbers and over-claims: Partly done. Textbook items rolled off and most "why" lines carry a figure, but the PJM fix replaced one unsourced cause with another. Rephrased as directive 1. No disagreement logged by the reviewer.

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
