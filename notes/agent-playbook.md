# Research page playbook

The working method for the daily writer agent. The reviewer agent edits this file after each review; the writer reads it at the start of every run and follows it. Hard rules live in the task prompts, not here.

## 1. What the page is for

A reader with ten minutes should leave knowing three things: what moved in power and renewables markets this week, why it moved, and how it connects to the two research pieces (the Aydem valuation model and the Türkiye power market paper). The tone is executive first, then academic, then market:

- Executive: the conclusion comes first. A reader who stops after the first two lines still gets the point.
- Academic: name the mechanism (merit order, scarcity pricing, cost of capital, capture price, tariff roll-off), state the data source and period, say what is uncertain.
- Market: real numbers with units and dates: prices, spreads, MW, deal sizes, tenors. If a number was not disclosed, say so.

## 2. Target structure (build toward it, one step per run)

Keep the existing page: narrative top section, two five-step walkthroughs, Market watch tab. Inside the Market watch tab, build toward this order:

1. **The week in one paragraph.** One claim, at most 60 words and at most two figures, opening with "Our read:" (critic, 26 Dec). Also update WEEK.s, the same finding in under 15 words: it feeds the dated "This week, as of ..." line under the page hero and must stay true to the lede. The read must not be contradicted by an item on the tab; if one cuts against it, name it. Its date always equals the signals "as of" date: whenever the signals move, re-date and check the paragraph. Türkiye figures (days at the cap, averages, hydro share) are stated once, in the signals block; the paragraph and trend cards refer to them ("see signals") rather than repeating numbers. End the paragraph with one sentence on Türkiye drawn from the signals or a Türkiye item, and keep the whole paragraph under 60 words (critic, 30 Dec).
2. **Trends (at most 3 cards).** Each card shows: a one-line claim written as a finding that carries its single strongest figure (and, where items differ, the range they show rather than only the items that fit), the "Our read" line, at most four evidence links (the strongest; the synthesis names the rest) and the watch line; the synthesis paragraph sits behind a "What the items show" tap. Card content: the claim (for example "Data-centre load is turning into a rate-design question"), two to three sentences of synthesis, the item links that support it (at least two items, ideally from two regions), one "What to watch" line with a date or trigger, and where it fits, a link to a step in the model or paper. A trend stays until the evidence stops supporting it; then it moves to the archive.
3. **Signals.** A small set of tracked figures, each with its source and date: Türkiye day-ahead month-to-date average, days at the cap, the latest day, and one water line (dam hydro share from TEİAŞ daily data; replace with a month figure or reservoir fill when a readable source gives one). Every signal row carries one "vs" reference with its source: the month to date against the previous month, the latest day against the day before, the water line against the previous reading, and say which hydro measure each figure is (TEİAŞ daily is dam plants only; EPİAŞ monthly is all hydro). The sources list gives one source per figure or day, not every copy read (critic, 30 Dec). Add a signal only when its data can be read from a source each run. Never estimate.
4. **Items by topic**: Prices, supply and demand; Generation; Investment; AI and data centres (headings only, no intro sentences). Each item shows its headline and "Why it matters" line, written plainly: "Our read" is used only in the lede and the three trend cards (at most 4 on the tab); the detail paragraph and sources sit behind a "Details and sources" tap. The 12 newest items show on load and the rest sit behind one "Show older" button, so the list stays at 25 at most and a new item pushes the oldest behind the button. Topic filter stays. Height cap (critic, 23 and 30 Dec): the Market watch tab stays under 6,000 px at 1280 px and under 6,500 px at 375 px, and the full page under 9,000 px at 375 px; when you add text or a chart, trim elsewhere in the same run and log both heights. On phones every link, button and summary in the tab is at least 32 px tall.
5. **Archive.** When there are past weekly paragraphs or retired trends, keep them on a separate page (briefs.html) linked from the tab, newest first, each dated.

Any new page must use the same look as the site (cream #faf7f1, red #c1121f, blue #0b4f8a, Literata serif) and link back to research.html.

## 3. Writing rules

- Lead with the fact, then the meaning. One idea per sentence. Aim for under 20 words per sentence.
- Every sentence carries a fact, a number or a clearly marked inference. Mark inference plainly ("This suggests", "Our read").
- "Why it matters" names a mechanism and carries a figure, a date or a named limit; a general truth with no number is not enough. When the source states the causes, report them, attributed (PJM names four drivers of its shortfall); when it does not, say so. Never add a cause the pages read do not state.
- "Why it matters" names a mechanism, not a feeling. Bad: "This is a key development for the sector." Good: "A minimum bill puts the cost of new plants on the large buyer rather than other customers."
- Banned words and habits: landscape, robust, pivotal, crucial, delve, navigate, unprecedented, game-changer, transformative, notably, it is worth noting, in today's, a testament to, poised to; rhetorical questions; lists of three used only for rhythm; adjectives that a number could replace. No em dashes.
- No "our calculation" that scales a foreign MW, MWh or price to a Türkiye total ("17% of Türkiye's consumption"); it tells the reader nothing. Compare prices across markets only when the instruments match, or state how they differ (critic, 30 Dec).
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
- Standing (25 Dec): take event dates and colour from the issuer's own release; mark any ratio you work out yourself as our calculation; trace trade-press numbers (especially AI-written sites) to the filing they cite. For each Türkiye price day, check Enerji Günlüğü against an AA report; show both when they differ. Cite the exact URL you read.
- Standing (26 Dec): tie each detail to the event it describes (background on an earlier tender is not the approved project); a release date is not a close date; keep a source's hedge ("may be related"); cite the pages that state each figure.
- Standing (27 Dec): a forward claim needs a page read today; round your own calculations honestly ("a little more than one day", not "close to"). Check each read against the items on the same tab, and report the causes a source names rather than adding your own.
- Standing (28 Dec): use the source's own term for each figure (TEİAŞ "üretim" is generation, "tüketim" consumption; PJM's $555/MW-day is a maximum willingness to pay, not a cap). For an update to an existing item, read the reports of the event itself.
- Standing (29 Dec): check for an earlier round before calling anything "first"; name the instrument the source names (FER X gives two-way contracts for difference, not tariffs). AA copies on Foreks, Haberler.com, Canlı Gaste and En Son Dakika read reliably for Türkiye price and TEİAŞ lines; cite only what loaded.
- Standing (30 Dec): an announcement date is not an event date; when two sources describe a contract differently, give both, attributed. Confirm each cited page loaded in this run before citing it; a trend headline gives the range the items show.
- Standing (31 Dec): quote or closely paraphrase what an organisation "names", "says" or "calls", keeping its hedges (PJM: load grew "in part due to data center development"); a claim made by a trade outlet or industry body goes to that outlet or body, never to the regulator whose release you cite; check "not disclosed" against the filing itself. An analyst remark on an unread page is not a source. Use the issuer's wording for contract length and scope.
- Standing (31 Dec): for Türkiye price and TEİAŞ pages, search for the exact figure in words ("1 milyon 60 bin 891") to surface AA copies that load (Haberler.com, Son Dakika, Foreks, Canlı Gaste). If a direct fetch is refused, search for the page's headline or key figure and read the URL the search returns.
- Standing (1 Jan): no decorative joins to Türkiye in a foreign item's "why"; end it on what the contract does in its own market and keep the filing's words for term ("for the duration of the agreement"). Attribute each figure only to a page read in this run; a change you work out yourself is "our calculation". Every signal row, including a closed month, carries a "vs" figure.
- 2027-01-02: When an item rolls off, search the trend texts, reads and "What to watch" lines for anything that leaned on it and rewrite them the same run. Trend 2's watch line still named the EEG 2027 state-aid decision two days after its item left the page.
- 2027-01-02: If the issuer's release or a counterparty's release does not load, do not quote it ("the release says about 70%", "OX2 says it signed a definitive agreement"); give the filing's figure and attribute any differing figure to the page that did load. Keep the filing's qualifiers: "no binding financing commitments", "state-backed", "potential" battery.
