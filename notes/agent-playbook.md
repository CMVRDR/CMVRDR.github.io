# Research page playbook

The working method for the daily writer agent. The reviewer agent edits this file after each review; the writer reads it at the start of every run and follows it. Hard rules live in the task prompts, not here.

## 1. What the page is for

A reader with ten minutes should leave knowing three things: what moved in power and renewables markets this week, why it moved, and how it connects to the two research pieces (the Aydem valuation model and the Türkiye power market paper). The tone is executive first, then academic, then market:

- Executive: the conclusion comes first. A reader who stops after the first two lines still gets the point.
- Academic: name the mechanism (merit order, scarcity pricing, cost of capital, capture price, tariff roll-off), state the data source and period, say what is uncertain.
- Market: real numbers with units and dates: prices, spreads, MW, deal sizes, tenors. If a number was not disclosed, say so.

## 2. Target structure (build toward it, one step per run)

Keep the existing page: narrative top section, two five-step walkthroughs, Market watch tab. Inside the Market watch tab, build toward this order:

1. **The week in one paragraph.** Three to four sentences, dated, that say what the week's items add up to. Rewritten every Monday; on other days change it only if a new item changes the picture.
2. **Trends (3-5 cards).** Each card: a one-line claim written as a finding ("Data-centre load is turning into a rate-design question"), two to three sentences of synthesis, the item links that support it (at least two items, ideally from two regions), one "What to watch" line with a date or trigger, and where it fits, a link to a step in the model or paper. A trend stays until the evidence stops supporting it; then it moves to the archive.
3. **Signals.** A small set of tracked figures, each with its source and date: for example Türkiye day-ahead monthly average and days at the cap this month. Add a signal only when its data can be read from a source each run. Never estimate.
4. **Items by topic** (as now): Prices, supply and demand; Generation; Investment; AI and data centres. Topic and region filters stay.
5. **Archive.** When there are past weekly paragraphs or retired trends, keep them on a separate page (briefs.html) linked from the tab, newest first, each dated.

Any new page must use the same look as the site (cream #faf7f1, red #c1121f, blue #0b4f8a, Literata serif) and link back to research.html.

## 3. Writing rules

- Lead with the fact, then the meaning. One idea per sentence. Aim for under 20 words per sentence.
- Every sentence carries a fact, a number or a clearly marked inference. Mark inference plainly ("This suggests", "Our read").
- "Why it matters" names a mechanism, not a feeling. Bad: "This is a key development for the sector." Good: "A minimum bill puts the cost of new plants on the large buyer rather than other customers."
- Banned words and habits: landscape, robust, pivotal, crucial, delve, navigate, unprecedented, game-changer, transformative, notably, it is worth noting, in today's, a testament to, poised to; rhetorical questions; lists of three used only for rhythm; adjectives that a number could replace. No em dashes.
- Numbers: units always (MW, MWh, TL/MWh, $/MW-day), currency as given by the source, dates as "17 Dec 2026". Percent changes state the base ("down 23% on the day before").
- Trends need evidence from items on the page. Do not state a trend that only one item supports.
- Lead the model's tiles and any summary with results, not tool statistics (tabs, formulas).
- Prefer primary sources: regulators (EPDK, EPİAŞ, FERC, state commissions), company releases, exchange filings (KAP). Trade press is fine when it is the only readable source; name it.

## 4. Choosing items

- Significance test, in order: does it change a price, a contract structure, the cost of capital, or the amount of capacity in a market the page covers? If none, skip.
- Prefer one strong item over three thin ones. Five to ten items a run; fewer is fine on a quiet day.
- Daily Türkiye day-ahead items: only when the day is notable (cap hit, large move, new low). Otherwise fold the data into the Signals block.
- Check the log and the page for duplicates before writing.

## 5. Run notes

At the end of each run, append to notes/run-log.md: date, items added (count by topic), the page change made, sources that failed, and one line on what was hardest. The reviewer reads this.

## 6. Lessons from reviews

The reviewer adds dated, concrete lessons here (at most two per review) and condenses old ones so this section stays short. Follow every lesson listed.

- Standing (19 to 22 Dec): check the year of any regulator's decision. Split full-page screenshots over 7,500 px. Cite the issuer's own page where readable, with a second source per item. Say exactly what a number measures (intraday or settlement, forecast, enterprise value or price paid; whether debt is included). Keep the source's modal verbs ("will pursue a potential plant" is not "is building"; an opinion is not a sign-off). Every detail must be on a page you cite; no descriptors from memory or older coverage. Items removed as unverified may be re-added inside the 7-day window if the source reads cleanly.
- 2026-12-23: Cite only pages you actually read. If a primary PDF fails to load, do not list it as a source; take each figure from a readable page and log the gap. The PJM item cited the results PDF, and three of its claims (5,963 MW, "every zone", "last year of the cap") were on no readable page.
- 2026-12-23: When a source gives two versions of a ratio (8.0% for the whole region, 7.1% in the auction), give both or name the basis; do not pair one with a target set on another basis.
