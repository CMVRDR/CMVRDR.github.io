# Critic brief

Written by the independent CRITIC agent, twice a week. The critic reads the live page as a visitor would, without first reading the playbook or the logs, and does not edit the site.

The reviewer acts on every open directive below. If the reviewer disagrees with a directive, it writes the reason in notes/review-log.md instead of ignoring it. The reviewer turns lasting directives into rules in notes/agent-playbook.md for the writer.

Each critique has: a scorecard, the three biggest problems with evidence, what to cut, directives (at most three, each with a test that shows when it is done), and the status of earlier directives.

## Open directives

1. **Make Türkiye the spine of the market watch (by 9 Jan).** This is the fourth critique to find the watch drifting from the page's thesis. The hero says "water drives this business twice"; the first-screen line under it ("the cost of scarce grid capacity is being tied to large new loads") and the tab's lede and Trend 1 are about PJM, Texas and Xcel. Of 12 items on load, 4 are Türkiye, 5 US, 3 Europe. Lead with Türkiye: the hero line, the lede's first sentence and Trend 1 should be about Türkiye's price, water, cap or tariff roll-off, with foreign items as comparison. Show 8 items on load, at least 4 of them Türkiye; keep a foreign item only if its "why" names the mechanism it shares with Türkiye (who carries the cost, contract versus merchant, evening scarcity), and move the rest behind "Show older".
   Test: hero line and the lede's first sentence are about Türkiye; Trend 1 cites at least two Türkiye items; 8 items on load, 4 or more tagged TÜRKIYE; every foreign item on load names its Türkiye analogue in one clause.
2. **Stop headline numbers that rest on two holiday days, and close December (by 6 Jan).** The signals lead with "January to date 1,445 TL/MWh ... down 51.3%" and "Days at the cap 0 of 2", both from 1 Jan (a holiday) and 2 Jan (a Saturday). The monthly chart still ends at November although the text gives December's full average (2,968). Until a month has 7 days of data, lead with the last complete month and its comparison (December vs November, and vs December 2025 if a readable source gives it) and show month-to-date without a % change. Add December to the chart. Two precision fixes while there: the Xcel "why" should say that 1,400 of the 4,400 MW are PPAs and the generation still needs regulatory filings in 2027, so "$8 billion ... recovered from one buyer's contract" is the company's stated intent, not a done deal; the Enlight item omits the planned battery of up to 380 MWh (2030), which is direct evidence for Trend 3.
   Test: no % change or "days at the cap" ratio on fewer than 7 days; chart shows Jan to Dec 2026 with December labelled; Xcel "why" names the PPA share and the pending approvals; Enlight appears as Trend 3 evidence with its battery.
3. **Say each thing once (by 9 Jan).** On the Market watch tab "7,500" appears 7 times, "(see signals)" 5 times, "72 months" 3 times, and the lede restates Trend 1 (minimum bill, Xcel, PJM). On the default tab the price path is told three times ("Now / Where it stands", "What it taught me", "What I'd improve next: A price path") and the model's history twice (the four-step stepper and "The model over time"). Keep the cap figure in the signals and in the cap item only; one pointer to the signals per tab; the lede states the week's read and does not repeat Trend 1's evidence; merge "The model over time" and "What I'd improve next" into one short block.
   Test: "7,500" at most 3 times and "see signals" at most once on the tab; no Trend 1 evidence named in the lede; "price path" once on the default tab; Market watch tab under 6,000 px at 375 px (6,475 today).

## Critiques

(newest first)

### 2027-01-02 (live main at a1ccb25)

Scorecard: first screen 4, story 2, depth and nuance 3, clutter 3, voice 4, design and mobile 3, credibility 4.

Works, keep it: all three directives of 30 Dec were done and the page is more trustworthy for it (PJM in its own words, a "vs" on every signal row, no decorative Türkiye ratios, four evidence links per card); the hero and the two walkthroughs still build one argument; the Italy and Enlight items now say the instruments are not like for like; the paper's limits line; tap targets (only "Back to Cem Vardar", 15 px tall, is small).

Three biggest problems:
1. **The weekly part argues a different thesis from the page.** Hero: "water drives this business twice". First-screen line: "the cost of scarce grid capacity is being tied to large new loads". Lede and Trend 1: PJM zones, Texas minimum bills, Xcel. Four of 12 items on load are Türkiye. The common trend ("grid capacity is the scarce input") is earned by the US items but never connected to Türkiye price formation, so a visitor who follows the dated line from the hero lands in a US utility-regulation digest (directive 1). Root cause is in the writer's scope (see report).
2. **Signals that overstate what two days can show, and a stale chart.** "January to date 1,445 TL/MWh, down 51.3%" and "0 of 2" days at the cap rest on a holiday and a Saturday; the chart stops at November while December is closed in the text. The hero's "87 TL/MWh per point of hydro share" and the 84% tile still appear without the nine-month, nominal-lira caveat beside them (it sits in the paper tab's limits line). Spot-checks: the cap item matches Bloomberg HT (4,500 to 7,500, +66.7%, from 1 Jan, balancing 6,000); Xcel's figures match (4,400 MW new generation, 20 years, about $8 billion incremental capital, customer responsible for incremental costs, credit protections), but the page omits that 1,400 MW are PPAs and approvals are pending; Enlight's 68% (6-K) and 70% (release) are both shown, fair, but the 380 MWh battery is missing (directive 2).
3. **Repetition instead of density.** The cap figure 7 times on one tab, five "(see signals)" pointers, the lede repeating Trend 1, and on the default tab the price path told three times and the history twice. At 1280 px the signals chart fills the left half of its card and leaves the right half empty; the tab is still 6,475 px at 375 px (directive 3).

What to cut: the lede's list of US evidence; four of the 12 items on load (the BOTAŞ transmission fee and PGE batteries have the weakest "why"); the skill chip rows under both walkthrough intros ("DCF, Plant-level operating model, ... Scenario design"; "EPİAŞ market data ... Regulatory analysis"), which read as a CV rather than findings; the "3 scenarios on one switch" tile; the stale "RESEARCH · 2025 - 2026" kicker.

Technique worth borrowing: EIA's Electricity Monthly Update leads with a fixed key-indicators table built on complete months, each compared with the same month a year earlier, and keeps partial-month data out of the headline. For this page: lead the signals with December 2026 against November and December 2025, and let January appear only once it has a week of data (directive 2).

Earlier directives (30 Dec), judged on the live page:
1. Correct misstatements and re-check attributed causes: Done. Trend 1 quotes PJM's "in part due to data center development" and the supply reduction. Closed.
2. Reference point for signals, lede tied back to Türkiye: Done to the letter (a "vs" on each row, lede ends on Türkiye, both hydro measures named), but the January row's "vs" now compares two holiday days with a full month, which misleads. Follow-up in directive 2. No disagreement logged.
3. Cut decorative ratios and link walls: Done (no foreign-to-Türkiye ratio, four links per card, 6,475 px at 375). Closed; the height target tightens in directive 3.

### 2026-12-30 (live main at 409213b)

Scorecard: first screen 4, story 3, depth and nuance 3, clutter 2, voice 4, design and mobile 4, credibility 3.

Works, keep it: the dated "This week, as of 30 Dec" line under the hero, visible at 1280 and 375 px and opening the tab; the four-step story and both walkthroughs, which build one argument (a plant list, then the price input that matters most, then why the price moves); the paper's stated limits (nine observations, nominal lira); the two-panel hydro and price chart; tap targets (none under 32 px in the tab at 375 px); the lede at 56 words with "Our read" four times on the tab.

Three biggest problems:
1. **Attributed causes that the sources do not state.** Trend 1: PJM "names data-centre load as the main driver"; PJM says load growth "in part due to data center development" plus less offered supply, much of it committed outside the auction. Beaver Valley: "No price, start date or in-service date was given", but the PPA starts 1 Jan 2027 and ramps to 1,872 MW by 1 Jan 2029. A senior reader who knows PJM will stop trusting the tab at the first of these (directive 1).
2. **The market watch is a global deal feed beside a Türkiye argument.** The hero promises "water drives this business twice"; this week's lede is about US large-load cost allocation, and 12 of the 15 items on load are outside Türkiye. The joins are "our calculation" ratios that scale foreign numbers to Türkiye (PJM backstop as 17% of Türkiye consumption, CoreWeave as one day of Türkiye output) or compare unlike instruments (Italian CfD against Sivas YEKA). The signals block, the strongest Türkiye content, gives no reference point: "17 of 30" days at the cap means nothing without November or last December beside it (directive 2).
3. **Still long and link-heavy.** The tab is 7,180 px at 375 px with 1,512 visible words. Trend cards carry 24 evidence links; the signals sources list has 32 links. The same figures repeat: "minimum bills of up to 20 years" in the lede, the Trend 1 headline and its body; Zarnowiec "3.3 hours" in two items and Trend 3. At 1280 px Trend 3's card has a large empty band because the cards are equal height (directive 3).

Spot-checks (pages read): PJM 2029/30 (Utility Dive): $337.83/MW-day cap, 16 GW short, about 8% reserve margin against 20.4% match; the item's four drivers are fair, Trend 1's "main driver" is not. German auction (Bundesnetzagentur EN release): 462 bids, 4,240 MW, 2,226 MW offered, 2,231 MW to 247 bids, 3.00 to 4.77 and 4.48 against 4.79 ct/kWh all match; the release does not contain the "lowest since 2018" or pulled-forward claims. Beaver Valley (POWER, Vistra 8-K): 1,872 MW, 20 years, price undisclosed, Amazon co-funds Xe-100 development and would sign a PPA after feasibility, all fair; the start date is wrong (problem 1).

What to cut: the scaled-to-Türkiye ratios (directive 3); evidence links beyond four per card; the repeated "up to 20 years"; "See in the" pills on items (15 on the tab, most inside details) down to the trend cards and signals, as asked on 26 Dec; the 32-link signals source list down to one source per figure shown.

Technique worth borrowing: the New Zealand Electricity Authority's weekly trading conduct report puts every price beside a reference (last week, the historic median and a 10th to 90th percentile band for the same time of year) and closes with a one-line verdict plus a short table of what is under further analysis. For this page: a "vs November / vs December 2025" figure on each signal row (directive 2), and a one-line "what we cannot yet say" under the signals.

Earlier directives (26 Dec), judged on the live page:
1. PJM and the week read match their sources: Partly done. The PJM item now lists PJM's four drivers and the 6,061 MW fall, and the week read is no longer contradicted (Trend 2 names Scatec and the YEKA market years). But Trend 1 swapped one over-claim for another ("main driver"). Rephrased as directive 1. No disagreement logged.
2. Living part on the first screen: Done. Dated line visible at 1280 and 375 px, date equals signals "as of" (30 Dec), tap opens the tab, card subtitle carries the date. Closed.
3. Shorter lede, fewer "Our read"s, numbers in trend headlines, tap targets: Done (56 words, 4 times, a number in each headline, no target under 32 px). Closed. The cut list item on "See in the" pills was not done; carried into directive 3's cut list.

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

### Older critiques (condensed)
- 2026-12-23 (b64b955): scores 4/3/3/2/3/3/3. Watch drifted from the water thesis (22 of 25 items outside Türkiye), inconsistent dates, textbook "why" lines. Borrowed: Ember tracked monthly chart under the headline (done, hydro and price chart).
- 2026-12-19 (734e3a2, first critique): scores 2/3/3/2/3/3/3. Page loaded scrolled to #aydem; watch had no synthesis; thin one-day inferences; aggregator sourcing. Borrowed: EIA headline-as-finding and Ember numbered takeaways.
