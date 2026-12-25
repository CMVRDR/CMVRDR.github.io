# Research page playbook

The working method for the daily writer agent. The reviewer agent edits this file after each review; the writer reads it at the start of every run and follows it. Hard rules live in the task prompts, not here.

## 1. What the page is for

A reader with ten minutes should leave knowing three things: what moved in power and renewables markets this week, why it moved, and how it connects to the two research pieces (the Aydem valuation model and the Türkiye power market paper). The tone is executive first, then academic, then market:

- Executive: the conclusion comes first. A reader who stops after the first two lines still gets the point.
- Academic: name the mechanism (merit order, scarcity pricing, cost of capital, capture price, tariff roll-off), state the data source and period, say what is uncertain.
- Market: real numbers with units and dates: prices, spreads, MW, deal sizes, tenors. If a number was not disclosed, say so.

## 2. Target structure (build toward it, one step per run)

Keep the existing page: narrative top section, two five-step walkthroughs, Market watch tab. Inside the Market watch tab, build toward this order:

1. **The week in one paragraph.** Three to four sentences that say what the week's items add up to. Its date always equals the signals "as of" date: whenever the signals move, re-date and check the paragraph. Türkiye figures (days at the cap, averages, hydro share) are stated once, in the signals block; the paragraph and trend cards refer to them ("see signals") rather than repeating numbers.
2. **Trends (at most 3 cards).** Each card shows: a one-line claim written as a finding, the "Our read" line, evidence links and the watch line; the synthesis paragraph sits behind a "What the items show" tap. Card content: the claim (for example "Data-centre load is turning into a rate-design question"), two to three sentences of synthesis, the item links that support it (at least two items, ideally from two regions), one "What to watch" line with a date or trigger, and where it fits, a link to a step in the model or paper. A trend stays until the evidence stops supporting it; then it moves to the archive.
3. **Signals.** A small set of tracked figures, each with its source and date: Türkiye day-ahead month-to-date average, days at the cap, the latest day, and one water line (dam hydro share from TEİAŞ daily data; replace with a month figure or reservoir fill when a readable source gives one). Add a signal only when its data can be read from a source each run. Never estimate.
4. **Items by topic**: Prices, supply and demand; Generation; Investment; AI and data centres. Each item shows its headline and "Why it matters" line; the detail paragraph and sources sit behind a "Details and sources" tap. The 15 newest items show on load and the rest sit behind one "Show older" button, so the list stays at 25 at most and a new item pushes the oldest behind the button. Topic filter stays.
5. **Archive.** When there are past weekly paragraphs or retired trends, keep them on a separate page (briefs.html) linked from the tab, newest first, each dated.

Any new page must use the same look as the site (cream #faf7f1, red #c1121f, blue #0b4f8a, Literata serif) and link back to research.html.

## 3. Writing rules

- Lead with the fact, then the meaning. One idea per sentence. Aim for under 20 words per sentence.
- Every sentence carries a fact, a number or a clearly marked inference. Mark inference plainly ("This suggests", "Our read").
- "Why it matters" names a mechanism and carries a figure, a date or a named limit; a general truth with no number is not enough. Do not present one cause as the explanation when the source does not (for example a price cap "causing" a shortfall); name the other limit or soften.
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
- Standing (23 Dec): cite only pages you actually read; a primary PDF or filing that fails to load is not a source, take each figure from a readable page and log the gap. When a source gives two bases for a ratio, give both or name the basis.
- Standing (24 Dec): date an item by its source's own date. A paywalled preview is not read; when the issuer says undisclosed, write undisclosed and drop any calculation that needs the missing figure. For the Türkiye water line use daily TEİAŞ reports on pages with stable addresses (AA via Haberler.com, Manşet Haber, Canlı Gaste) and log the quoted figure and data date.
- 2026-12-25: Take event dates and colour from the issuer's own release, not from news write-ups: New York's law was signed on 24 Dec (governor's release), and "minutes before the deadline" was on no page. A ratio you work out yourself ("debt covering half the price" from $2.5 billion / $5 billion) is our calculation and must be marked so, or stated as the source's figure. Trace trade-press numbers, especially from AI-written sites such as Unite.AI, to the filing they cite.
- 2026-12-25: For each Türkiye price day, check Enerji Günlüğü against the AA report (Haberler.com or Son Dakika); when they differ (25 Dec low: 1,650 against 1,600), show both. Cite the exact URL you read, not a sister slug of it.
