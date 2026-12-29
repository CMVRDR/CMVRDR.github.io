# Review log

One entry per reviewer run: facts checked, errors found and fixed, editorial scores (1-5: clarity, synthesis, evidence, voice, design), publish decision, playbook changes.

## 2026-12-19 (set-up)
- Published the 19 Dec drafts to main by hand at Cem's request. Playbook created. Daily review starts 20 Dec.

## 2026-12-19 (critic directives, done by hand at Cem's request)
- Directive 1 (jump on load): done. The hash is written only when a tab is clicked; a fresh load starts at scrollY 0 at 1280 and 375 px with no hash.
- Directive 2 (Türkiye signals): done. Five daily day-ahead items removed and replaced by a dated "Türkiye day-ahead signals" block: December to date (1 to 20 Dec, average of provisional daily averages from 20 Enerji Günlüğü reports), days with an hour at the cap (10 of 20), latest day, and October and November from EPİAŞ monthly reports (2,925 and 2,851 TL/MWh; 42 and 33 hours at the cap; hydro 26.3% and 28.9%). October and November added to the narrative price chart, the hours-at-cap chart and the hydro scatter as hollow or outlined marks, outside the paper's fit. Note: EPİAŞ's September report gives 2,742.43 TL/MWh and 26.35%, slightly different from the paper's 2,745 and 26.5%; paper values kept.
- Directive 3 (point of view, cut to fit): done. Tab opens with a dated three-sentence week paragraph and three trend cards (data-centre conditions, re-contracting as tariffs end, storage attached to solar), each with evidence links to at least three items and a "what to watch" line. Items cut from 40 to 25; region filter row and "Value chain" label removed. No walkthrough link used more than four times.
- Critic spot-checks fixed: the 18 Dec midday inference and the Calibrant and European Energy items are gone; GCC grid and CPIA "why" lines rewritten.
- Checks: no JavaScript errors, no overflow at 1280 and 375 px; evidence links reset the topic filter and scroll to the item.
- Scores: clarity 4, synthesis 4, evidence 4, voice 4, design 3. Published to main.

## 2026-12-20 (daily review, Sunday)
- Writer ran (06:53, d4e430d): five new items (EPDK demand-response payments, NDRC grid-asset buyback, China NBS Jan-Nov output, Enel 205 MW US wind, Strata $225m loan), five older items rolled off, 84% tile gained "R², 9 months, Jan-Sep 2026".
- Facts checked: the 84% tile against the paper PDF (section 5: hydro share "accounts for 84% of the month-to-month variation in price", nine monthly observations, Jan-Sep 2026): correct.
- The five new items could not be checked: every source fetch (Enerji Günlüğü, TaiyangNews, Yahoo Finance, Mercom) was refused in this unattended run before reaching the site. Under the rule "if the source cannot be read, remove the item", all five were removed. No error was found in them; they are unverified, not wrong. The writer may re-add them on 21 Dec if they are still inside the 7-day window, ideally from primary sources (see playbook section 6).
- Week paragraph, trend cards and signals unchanged by the writer; no new sentences to check.
- Hard rules: no breach on the page, in notes/ or in commit messages. Code comment updated from "at most 40 items" to 25.
- Visual check at 1280 and 375 px: fresh load at scrollY 0 with no hash; no JavaScript errors (Google Fonts blocked in the review sandbox only); no horizontal overflow; topic filters (20/5/2/8/5) and all 12 trend evidence links work.
- Scores: clarity 4, synthesis 4, evidence 3 (no new sourced facts today; aggregator share still high), voice 4, design 3.
- Critic directives: 1 (jump on load) test passes again at both widths. 2 (signals) test passes: no daily day-ahead items, dated signals block, Oct and Nov on the paper charts. 3 (point of view) test passes: three-sentence dated paragraph, three cards each citing 3 to 5 items, 20 items visible, no walkthrough link used more than four times. All three look done ahead of their dates; the critic should confirm.
- Weekly retrospective (first week, one earlier review): patterns are reliance on aggregators and syndicated copies (TaiyangNews, Yahoo/Oilprice, Kalkine) and items whose "why" reaches for the same paper hooks. Playbook section 6 updated.
- Publish: yes, the page without the five unverified items.

## 2026-12-21 (daily review, Monday)
- Writer ran (06:54, 1c408d7): eight new items, Hubei item extended with Shanghai, week paragraph rewritten, trends and signals updated, briefs.html created. The archived 19 Dec paragraph matches the version that was live.
- Access: most of the URLs the writer cited were refused by a permission gate in this run and were not resent. Every new item was checked instead against another primary or independent page found by search, and the page now cites the pages that were read. Partial exceptions are listed below.
- Errors and unsupported claims fixed:
  - Britain: "86 GW of demand" and "housing" were not in any page read; removed. NESO, Recharge and Grid Alert now cited.
  - European gas: the 69.80 close, the 67.00 low and the weekly power prices for Spain, France and Italy could not be confirmed; removed. Now 69.1 EUR/MWh during 17 Dec, with storage at 56.75% (EU) and 44.8% (Germany) on 16 Dec.
  - Saudi Round 8: the 25-year PPA term was only second-hand; removed.
  - Texas: the minimum bill rests on 85% of contracted peak or on demand at the monthly peaks, not "at least 85%".
  - Hubei and Shanghai: the 12-year term was confirmed for Hubei only. Shanghai volume checked by subtraction (2,134.7 less 1,314.1 = 820.6 GWh), now "about 821".
  - Enel: the 1.3 billion is the enterprise value of the whole portfolio; the reports do not say whether the 355 million includes debt. Caveat added to the per-MW figure.
  - China: 1,380 GW is a year-end forecast; output covers larger producers only. Both now stated.
  - Baltica 3: PGE buys and passes the stake to Skyborn under a separate deal; investment decision planned for early 2029 added.
- Signals: 21 Dec average, low and cap confirmed (Anadolu Agency copy); December average recomputed (2,989.5, rounded 2,990). For 20 Dec the zero low and 3,876 high were confirmed; the hours, the average and the first 20 days are carried over from the 19 Dec set-up and were not re-read.
- Synthesis: week paragraph rewritten around rationing of grid access by price or by date, and the surplus-to-scarcity swing in Türkiye. Trend 1 read rewritten, since Britain's pause is not a cost-allocation rule.
- Hard rules: no breach on the page, in notes/ or in commit messages.
- Visual check at 1280 and 375 px: no JavaScript errors, no overflow, no overlapping chart labels; filters (25/7/3/9/6) and all 14 evidence links work.
- Scores: clarity 4, synthesis 4, evidence 4, voice 4, design 3.
- Critic directives: 1 (jump on load) test passes. 2 (signals) test passes; signals now to 21 Dec. 3 (point of view) test passes: four sentences, three cards, 25 items, no walkthrough link used more than four times. Also from the critic's cut list: the "27 linked tabs" and "~2,900 formulas" tiles are replaced by two results already in the model section (72% hydro; all plants at market from 2029). The critic should confirm all three as closed.
- Publish: yes.

## 2026-12-22 (daily review, Tuesday)
- Writer ran (06:49, 8736b32): six new items, six rolled off (list at 25), trends 2 and 3 extended, signals to 22 Dec, three item texts trimmed.
- Access: the first fetch of every cited URL was refused by the permission gate (unattended run). Each URL was then found by web search and read; all seven new sources or an equivalent page were read today.
- Facts checked: Vistra release (SEC), NS Energy and Construction Review (Apex), SolarQuarter, TradeArabia and PV Tech 2019 (Amin), Paratic and KAP 28 Jan 2026 (Türk Altın), monte.business and Bytes Europe (Montenegro), TaiyangNews 21 Dec (Xinjiang), Enerji Günlüğü 22 Dec (signals).
- Errors and unsupported claims fixed:
  - Beaver Valley: the X-energy plant is a "potential" plant to be pursued, and Amazon "would" sign a power contract only after a feasibility finding. The draft said Amazon was "committing to buy its power". Reworded.
  - Apex: the Coldwater battery sits beside Apex's existing Coldwater Solar facility in Branch County; "operating solar farm" was not in the sources. Power Technology replaced by NS Energy (same story, readable).
  - Amin: "Dubai-based" and "105 MWac" were in no page read; removed. The 23-year PPA dates from 2019 (PV Tech); now stated. "OQ and Bahwan remain shareholders" softened to "are also shareholders". Zawya and SaudiGulf Projects replaced by SolarQuarter, TradeArabia and PV Tech.
  - Türk Altın: the January agreement is a board approval dated 28 Jan 2026 with Erciyes Anadolu Holding; a group company owned the plants. Sources now Paratic (17 Dec) and the KAP disclosure of 28 Jan; Foreks and CNBC-e not read.
  - Montenegro: the competition agency gives an opinion on state aid; it does not sign off. Reworded. The €149 million is now marked as our calculation. Serbia Energy (not read) replaced by Bytes Europe.
  - Xinjiang and the 22 Dec signals: all figures confirmed (low 1,700.09 at 12:00, high 4,189.61 at 17:00, +21.74% on 21 Dec; provisional prices).
- Synthesis: trend 2 body rewritten so the new long contracts are the synthesis ("buyers sign long terms in place of tariffs") rather than an added sentence. Week paragraph unchanged (dated 21 Dec, still accurate).
- Hard rules: no breach on the page, in notes/ or in commit messages. The two "—" characters in research.html are n/a placeholders in the plant table, not prose.
- Visual check at 1280 and 375 px: no JavaScript errors (only the blocked Google Fonts request in this sandbox), no overflow, no overlapping chart labels, load at scrollY 0 with no hash; topic filters 25/7/2/8/8; all 17 evidence links land on their item.
- Scores: clarity 4, synthesis 4, evidence 4, voice 4, design 3.
- Critic directives: all three were closed on 21 Dec and still pass today (no hash on load; signals block dated 22 Dec; four-sentence paragraph, three cards, 25 items, no walkthrough link used more than four times). No new critique since 19 Dec.
- Publish: yes.

## 2026-12-23 (daily review, Wednesday)
- Writer ran (06:48, 8662564): four new items (PJM 2029/30 results, Statkraft Ireland, SPIC Weifang, Tianjin), three rolled off (HUMAIN, Texas AWS, Spanish VPPA), trends 1 to 3 and signals updated to 23 Dec, two item texts trimmed.
- Access: the first fetch of each cited URL was refused by the permission gate; each was then found by web search and read. The PJM results PDF and PJM Inside Lines could not be read today.
- Facts checked: MGRID and FinScans (PJM), APPA on the 2028/29 auction, Statkraft release via GlobeNewswire (finanznachrichten), TaiyangNews 22 Dec, SMM 18 Dec (Tianjin), Enerji Günlüğü 23 Dec (signals). Arithmetic rerun: (65,408.86 + 3,089.10) / 23 = 2,978.17; 3,089.10 / 2,629.14 = +17.49%.
- Errors and unsupported claims fixed (PJM item, which cited a PDF that could not be read today):
  - "Every zone cleared at the cap": the pages read say prices "across the region"; reworded.
  - "$325.00" for 2028/29: confirmed as $325/MW-day by APPA, now cited.
  - "Forecast peak load rose 5,963 MW, mainly from large loads": not on any page read. Now 171,916 MW, about 6,000 MW above the previous auction's forecast, growth mostly from data centres (MGRID).
  - "8.0% against a 20.4% target": 8.0% is the whole-RTO margin; the auction figure is 7.1%. Both now given.
  - "Last year of the cap and floor under the existing rules": no quote found. Replaced by what two pages support: the collar covered four auctions (APPA) and this was the fourth (FinScans). Trend 1 sentence and watch line changed to match.
  - 10,933 MW of FRR capacity and "more than double the two previous shortfalls" added from MGRID. PJM PDF dropped from the sources; FinScans and APPA added.
- Statkraft, SPIC, Tianjin and signals: all figures confirmed. Tianjin gains SMM as second source and the Tianjin DRC first-batch listing. Statkraft gains the GlobeNewswire copy as second source.
- Synthesis: each trend card still cites five or six items. Week paragraph (21 Dec) unchanged and still accurate.
- Hard rules: no breach on the page, in notes/ or in commit messages.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts in this sandbox), no overflow, load at scrollY 0 with no hash; filters 25/6/4/9/6; all 17 evidence links land on their item. Charts unchanged.
- Scores: clarity 4, synthesis 4, evidence 4 (PJM rests on secondary pages today), voice 4, design 3.
- Critic directives: all three still pass (no hash on load; signals dated 23 Dec; four-sentence paragraph, three cards, 25 items, no walkthrough link used more than four times). No new critique since 19 Dec.
- Publish: yes.

## 2026-12-24 (daily review, Thursday)
- Writer ran (06:56, 8b6d3f9): four new items (New Era Texas lease, German solar auction, Shell / Silicon Ranch, Ningxia shared battery), four rolled off, week paragraph re-dated to 24 Dec, signals renamed "price and water" with a dam hydro line.
- Access: the first fetch of every cited URL was refused by the permission gate; pages were then found by web search and read. The SEC 8-K, Windkraft-Journal, EIN Presswire, Canlı Gaste and Enerji Ekonomisi pages could not be read today.
- Facts checked: New Era lease release (23 Dec) and PPA release (21 Sep) via Finviz; Bundesnetzagentur release and Solarserver (22 Dec); OGJ, AJOT and citybiz (Apollo) on Shell; Hengtong release via MENAFN; Enerji Günlüğü 24 Dec prices; TEİAŞ daily dam shares via Haberler.com (21 Dec), Manşet Haber (18 and 2 Dec) and Ankara Gündem (8 Dec).
- Errors and unsupported claims fixed:
  - Shell: the 32% stake came from a paywalled Nashville Business Journal preview; Apollo's release says the stake size and terms were not disclosed. 32% and the "$4.6 billion for all equity" calculation removed; item now says the stake size is undisclosed, adds Apollo becoming largest shareholder with a minority interest and the Sprng buyer (Aditya Birla Renewables). Sources now OGJ, AJOT, citybiz.
  - New Era: dated 22 Dec; the lease release is dated 23 Dec. Re-dated. The 8-K could not be read; sources now the company's lease and PPA releases. Added the $348 million average annual rent from the release.
  - German auction: "head of the German solar industry association" is Carsten Körnig of BSB (Bundesverband Solar- und Batteriewirtschaft); named. Windkraft-Journal (not read) replaced by the Bundesnetzagentur release itself. All figures confirmed.
  - Ningxia: "eight months after groundbreaking" is not in the release (it says broke ground in April 2026); reworded. All other figures confirmed.
  - Signals water line: 28.6% on 22 Dec and 27.4% on 13 Dec could not be read on any page; replaced by 27.6% on 21 Dec, 27.2% on 18 Dec and 25.6% on 8 Dec, keeping 23.2% on 2 Dec (confirmed). Week paragraph now cites 27.6% on 21 December.
  - 24 Dec prices confirmed: 3,078.49, low 1,881.98 at 23:00, cap at 08-09 and 17-18, down 0.34%. The 17-19 range in the report refers to 23 Dec, so the writer was right to leave it out.
- Synthesis: trend cards still cite five or six items each. Trend bodies now sit behind a "What the items show" tap; the claim, "Our read", evidence and watch line stay visible.
- Hard rules: no breach on the page, in notes/ or in commit messages. The "—" characters are n/a placeholders in the plant table.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts here), no overflow, load at scrollY 0 with no hash; 15 items on load, "Show 10 older items" brings all 25; all 18 evidence links reach their item, including the older ones (the list expands); details taps and "See in the paper" buttons work. Timeline now has four steps.
- Scores: clarity 4, synthesis 4, evidence 3 (two unverified figures and an unread source reached the draft), voice 4, design 4.
- Critic directives:
  1. Done: week paragraph and signals both dated 24 Dec; days at the cap appear once with a number (signals, 13 of 24); December water line with dates and sources. Playbook 2.1 changed to match.
  2. Mostly done (reviewer): item detail and sources behind a "Details and sources" tap; 15 items on load, rest behind "Show older"; "Go deeper" paragraph and the tab label removed so the three cards are the one navigation; narrative step 5 "Connect them" removed. Height: full page 6,360 px at 1280 and 9,850 px at 375 (from the tab bar down about 5,200 and 8,300). The full-page phone figure is still above 9,000; next run trims the signals block and group intros on phones.
  3. Done: PJM and trend 1 name interconnection and build times (writer). Reviewer rewrote 14 "why" lines (SPIC, Xinjiang, Vistra, Apex, EPDK, UK grid, EU gas, EEG, Georgia, Hubei, Louisiana, YEKDEM, German auction, Shell) so each carries a figure, date or named limit; Iberdrola, Amin, Arevon rolled off.
- Playbook: sections 2.1 to 2.4 and 3 rewritten for the directives; two lessons (source dates and paywalled previews; stable pages for the water line); 23 Dec lessons condensed.
- Publish: yes.

## 2026-12-25 (daily review, Friday)
- Writer ran (06:53, 27bad9b): three new items (New York data-centre law, China Jan-Nov capacity, BXDC / AWS), three rolled off (Türk Altın, European gas, Baltica 3), week paragraph and signals to 25 Dec, phone height trimmed.
- Access: the first fetch of every cited URL was refused by the permission gate; pages were then found by web search and read. Spectrum News, WXXI, Finviz, the SEC exhibit, REBusinessOnline and Milli Gazete (23 Dec hydro) could not be read today.
- Facts checked: Governor of New York release and WBNG (24 Dec); SMM (24 Dec) and TaiyangNews (25 Dec) on NEA data; BXDC release via Business Wire on Morningstar, citybiz, ConnectCRE, Unite.AI, The Inference and the 16 Nov 8-K via Stock Titan; Enerji Günlüğü and AA (Haberler.com, Son Dakika) for 25 Dec prices; AA via Manşet Haber (23 Dec) and Canlı Gaste (22 Dec) for dam hydro. Arithmetic rerun: 74,524.87 / 25 = 2,980.99; 2,948.42 / 3,078.49 = -4.23%; 142 / 0.517 = 274.7 and 83.44 / 1.011 = 82.5, shares 37% and 23%; $5,000m / 647 MW = $7.7m per MW.
- Errors and unsupported claims fixed:
  - New York: signed on 24 Dec (governor's release dated 24 Dec, WBNG "Thursday"), not "late on 23 December"; "minutes before the deadline" is on no page read; removed. WXXI's "length unclear, changes in January" could not be read; replaced by the release: the six-month extension starts once the state's environmental review is complete, and the Assembly sponsor says it runs to the end of 2027. Sources now the governor's release and WBNG. Item date 24 Dec.
  - BXDC: 647 MW, Indiana / Mississippi split, 12-year lease and 2.75% escalator now traced to the 16 Nov 8-K (nine buildings in Indiana, four in Mississippi; 75.1% there, 75% in the release). "Debt covering half the price" is on no page; the filing gives about $2.5 billion of new mortgage loans, now stated as that. Unread Finviz, SEC exhibit and REBusinessOnline links replaced by the Business Wire release, the 8-K, The Inference and citybiz.
  - Signals: 25 Dec low is 1,600 TL/MWh at 04:00 in two AA reports, 1,650 in Enerji Günlüğü; both now shown. Average, change, cap hour (17:00 only) confirmed. Dam hydro 29.2% (23 Dec) and 28.6% (22 Dec) confirmed; the unread Milli Gazete link replaced by Manşet Haber, Canlı Gaste link corrected to the page read.
  - China: all figures confirmed (TaiyangNews gives 48.4% for the solar fall; SMM 48.3% kept as cited).
- Rewrites: "why" lines for Dubai and Shanghai now carry figures (2.485 US cents/kWh, 9.6 GWh, 1.6 GW for six hours; 4 GW / 16 GWh, costs not given).
- Synthesis: trend 1 gains New York (seven items); trends 2 and 3 cite six items each. Week paragraph dated with the signals.
- Hard rules: no breach on the page, in notes/ or in commit messages.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts here), no overflow, load at scrollY 0 with no hash; 15 items on load, 25 after "Show older"; topic filters 25/6/5/5/9; all 19 evidence links reach their item. Charts unchanged.
- Scores: clarity 4, synthesis 4, evidence 3 (a wrong signing date, an unsourced debt share and an unread source reached the draft), voice 4, design 4.
- Critic directives:
  1. Done (since 24 Dec, still passes): week paragraph and signals both 25 Dec; days at the cap once with a number (14 of 25); dated water line with sources.
  2. Done: Market watch tab 5,045 px at 1280 (target 6,000); full page 8,915 px at 375 (target 9,000); 15 items on load; one navigation row; no empty stepper step.
  3. Done: PJM and trend 1 name interconnection and build times; in the 25 items every "why" now carries a figure, date or named limit (Dubai and Shanghai fixed today).
- Publish: yes.

## 2026-12-26 (daily review, Saturday)
- Writer ran (06:56, 3615fcd): four new items (Metgün Sivas YEKA wind, Hidroelectrica floating solar and storage, Scatec Buciumi battery, LEAG Mehrum battery), four rolled off, week paragraph and signals to 26 Dec, a 2026 monthly hydro share and price chart in the signals block.
- Access: the first fetch of every cited URL was refused by the permission gate; pages were then found by web search and read. Borsa Gündem, Patronlar Dünyası, Investing.com, Bursa.ro, Business24, the Scatec release page and the Manşet Haber 24 Dec page could not be read today.
- Facts checked: Metgün via Borsatek (KAP text, 22 and 25 Dec), Endeks24 (23 Dec), Foreks (2 Nov) and USC Markets (25 Nov); Hidroelectrica via Financial Intelligence, Economica.net and Știrile ProTV (22 Dec); Scatec via the EBRD release (22 Dec), SolarQuarter (24 Dec) and Romania Insider; LEAG via Energy-Storage.News (21 Dec) and EqualOcean (22 Dec); 26 Dec prices via Enerji Günlüğü, AA on Son Dakika and Canlı Gaste; 24 Dec dam hydro via AA on Haberler.com, Son Dakika and En Son Dakika. Arithmetic rerun: 77,354.92 / 26 = 2,975.19; 2,830.05 / 2,948.42 = -4.01%; 23.4 / 52 = 45%; days at the cap 14 listed.
- Errors and unsupported claims fixed:
  - Metgün: 72 months run from contract signing (Endeks24, Foreks), so "sells at market for 72 months ... six years of day-ahead swings" overstated the market period; reworded, also in trend 2. The €9.6 million fee is before VAT; stated. Unread sources (Borsa Gündem, Patronlar Dünyası, Investing.com) replaced by Borsatek (two KAP texts), Endeks24 and USC Markets. All other figures confirmed (320 MW, largest of seven sites, €30,000/MW, 3.50 euro cents/kWh, approval 25 Nov, fee paid 22 Dec to EPİAŞ, €32 million guarantee, signing planned 29 Dec).
  - Hidroelectrica: "reservoirs of five hydro plants, Ipotești to Izbiceni" is from economica.net's background on a spring tender for 90 MW, not the approved project; now "hydro reservoirs of the lower Olt". Other figures confirmed (1.41 billion lei excl. VAT, 22 Dec EGM, 100 MWp, 200 MW / 800 MWh, 124.7 GWh, 48 months, funding not stated). Unread Bursa.ro and Business24 replaced by Financial Intelligence and Economica.net.
  - Scatec: no page read gives a financial-close date; "on 22 December" replaced by the EBRD release date. "No offtake contract" softened to "fully merchant" (the EBRD's words). Unread Scatec release replaced by the EBRD release. Capex, debt, InvestEU, BCR, equity and H2 2028 confirmed (SolarQuarter for BCR and timing).
  - LEAG: Energy-Storage.News says the timing "may be related" to a 1 January deadline (FID, with operation by 1 August 2029 for the grid-fee exemption); "links the timing" overstated it, now hedged. Signing date differs (EqualOcean 19 Dec, Energy-Storage.News announced 20 Dec); the item gives none. Other facts confirmed.
  - Signals: all 26 Dec figures and 27.7% on 24 Dec confirmed; unread Manşet Haber link replaced by Haberler.com.
- Synthesis: trend 2 (seven items) and trend 3 (seven items) gain the new items with figures the items alone do not give in combination; no trend rests on one item. Week paragraph dated with the signals.
- Hard rules: no breach on the page, in notes/ or in commit messages. The two "—" characters are n/a placeholders in the plant table.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts here), no overflow, load at scrollY 0; new hydro and price chart has no overlapping labels (20 labels checked) and reads at 375; 15 items on load, 25 after "Show older"; filters work; all 21 evidence links reach their item.
- Height: after my fixes the phone page was 9,054 px; trimmed the dam hydro row (three earlier days instead of six; all sources stay in the list) and three item lines. Now 8,986 px at 375 and the tab about 5,260 px at 1280.
- Scores: clarity 4, synthesis 4, evidence 3 (four items cited pages that could not be read and carried one misattributed detail, one wrong close date and one unhedged claim), voice 4, design 4 (the chart puts the water thesis on the tab, as the critic proposed).
- Critic directives: 1 Done (still passes: one date, days at the cap once, dated water line, now with a monthly chart). 2 Done (5,260 px at 1280, 8,986 px at 375, 15 items, one navigation row, no empty step); the height cap is now a playbook rule in 2.4. 3 Done (every "why" among today's items carries a figure, date or named limit; LEAG's hedged).
- Playbook: two lessons (tie details to their event, keep a source's hedge; cite pages that state the figure); 25 Dec lessons condensed into one standing line; height cap added to 2.4.
- Publish: yes.

## 2026-12-27 (daily review, Sunday)
- Writer ran (06:52, 79e0bc1): two new items (BOTAŞ 2027 transmission fee ceiling, CoreWeave Mississippi), two rolled off (EPDK demand response, LEAG), week paragraph and signals to 27 Dec, Montenegro item trimmed.
- Access: the first fetch of every cited URL was refused by the permission gate; pages were then found by web search and read. The AA 27 Dec price page on Haberler.com and the Enerji Ekonomisi page could not be read today.
- Facts checked: BOTAŞ via Endeks24, Ekonomim and Manşet Haber (38.55 kuruş, 0.385519 TL/m³ excl. VAT, 33.21 in 2026, +16.1%, decision 15170, board 24 Dec, Gazette 27 Dec issue 33473, entry 0.81 and exit 24.66 kuruş, revenue cap 37.57 billion TL, +6.38% per Endeks24); CoreWeave via its project page, WLOX (21 Dec, "Monday"), Environment+Energy Leader and DCD (140 MW, I-59 South Industrial Site, more than $6.1 billion in phases, Mississippi Power, pays for electricity and electrical infrastructure, no dates); 27 Dec prices via Enerji Günlüğü (1,946, low 350 at 12:00, high 3,199 at 18:00, -31.24%, no hour at the cap); 25 Dec generation via AA on Canlı Gaste and Haberler.com (1,062,562 MWh, dam hydro 27.9%); PJM via its own 22 Dec release and Utility Dive. Arithmetic rerun: 79,300.92 / 27 = 2,937.07; 38.55 - 33.21 = 5.34; 140 x 8,760 = 1,226,400 MWh.
- Errors and unsupported claims fixed:
  - BOTAŞ: "January sale prices are due on 31 December" rested on an Enerji Ekonomisi page that could not be read; cut, with its source. The "why" now adds that daily entry and exit capacity fees fall (Endeks24 table).
  - CoreWeave: 1.23 TWh is a little more than one day of Türkiye's 1.06 TWh, not "close to one day"; reworded. DCD added as a source.
  - Signals: the unread AA 27 Dec price link replaced by the AA 25 Dec generation page on Haberler.com, which was read. All figures confirmed.
- Critic directives (26 Dec):
  1. Done: PJM "why" now gives PJM's four stated drivers and the 6,061 MW fall in offered supply with 1,344 MW of new generation and uprates (PJM release added as first source, FinScans dropped). Trend 1's read no longer asserts an interconnection limit; its watch line is PJM's proposed March backstop procurement (needs FERC approval, per the release). The week read was rewritten and Trend 2's read now names Scatec (fully merchant) and Metgün's market years as the counter-case, with Scatec added to its evidence.
  2. Done: a dated line under the hero paragraph ("This week, as of 27 Dec: ...") built from SIG.asof and a new WEEK.s field, opening the Market watch tab; the tab subtitle reads "Weekly brief, as of 27 Dec 2026". Visible without scrolling at 1280x800 (bottom 528 px) and 375x740 (bottom 529 px).
  3. Done: lede 48 words, one claim, two figures; "Our read" 4 times on the tab (lede and three trend cards; seven item lines rewritten plainly, the Tianjin "why" replaced by a storage-to-solar ratio); each trend headline has a number (20 years, 20 years, 9.6 GWh / 3.2 GW); at 375 px no link, button or summary in the tab is under 32 px. Group intro sentences and the AI group's "See in the paper" pill removed, as the critic's cut list asked.
- Synthesis: three trends, eight, eight and seven items; no trend rests on one item.
- Hard rules: no breach on the page. In notes/run-log.md the 26 Dec line quoting the withdrawn valuation conclusion was reworded so the public repo states no buy/sell view; past commit messages state none.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts here), no overflow, load at scrollY 0; 15 items on load, 25 after "Show older"; filters 15/4/4/3/4; all 23 evidence links reach their item; 20 chart labels, no overlaps. Heights: tab 4,883 px at 1280; full page 8,998 px at 375.
- Scores: clarity 4, synthesis 4, evidence 3 (an unread forward claim and a loose rounding reached the draft), voice 4, design 4.
- Weekly retrospective (20 to 27 Dec): the same four error patterns recur. (1) Pages cited but not read, every day (Windkraft-Journal, Finviz, Borsa Gündem, Enerji Ekonomisi today). (2) Details lifted from background or older coverage and tied to the wrong event (Olt reservoirs, New York "minutes before the deadline", BXDC debt share). (3) Dates taken from URLs or memory rather than the issuer (New Era, New York, Scatec close). (4) Causal reads that go beyond the source or ignore counter-items (PJM interconnection, the merchant read). Playbook changed: lede, WEEK.s, headline figure, "Our read" limit, no group intros, 32 px tap targets and attributed causes are now rules in sections 2 and 3; two lessons added; 26 Dec lessons condensed.
- Publish: yes.

## 2026-12-28 (daily review, Monday)
- Writer ran (06:51, 6248421): two new items (PJM backstop answer to FERC, Aksa Afyonkarahisar wind with storage), an update to the Montenegro item, two rolled off (Georgia PSC, Shanghai), 27 Dec paragraph archived to briefs.html, new week paragraph, signals to 28 Dec.
- Access: the first fetch of every cited URL was refused by the permission gate; pages were then found by web search and read. MGRID (27 Dec), Sanayi Gazetesi, Sözcü, the Haberler.com 26 Dec page and the Montenegro Business 26 Dec page could not be read today. The PJM answer PDF was read in part (first quarter verbatim).
- Facts checked: PJM via its 22 Dec answer (ER27-454-000), the July fact sheet, PJM Inside Lines on the amended proposal and POWER (23 Dec); Aksa via Borsatek (KAP text, 21 Dec), Endeks24 and Paratic; Montenegro via Balkan Green Energy News and N1 (both 25 Dec); 28 Dec prices via Enerji Günlüğü and AA (Son Dakika, Canlı Gaste); 26 Dec TEİAŞ data via AA on Canlı Gaste. Arithmetic rerun: 82,627.32 / 28 = 2,950.98; 3,326.40 / 1,946 = +70.94%; 555 / 337.83 = 1.643; 990,315 / 24 = 41,263; 6,831 / 41,263 = 16.6%; 115.7 / 120 = 0.96 h; days at the cap 15 listed.
- Errors and unsupported claims fixed:
  - PJM backstop: "covers the 6,831 MW shortfall" overstated it; the target is the lesser of expected large-load growth and the 6,831 MW (PJM answer). "$555/MW-day weighted-average price cap" is PJM's "maximum willingness to pay equal to a MW-weighted average of $555/MW-day"; reworded. Added PJM's own statement that assigning cost directly to large loads would intrude on states' retail jurisdiction (answer, verbatim), which the week read rests on. "Türkiye's average load of 42,656 MW" used 1,023,751 MWh, which is generation; replaced by consumption 990,315 MWh / 24 = 41,263 MW, so "about 17%" not 16%. Unread MGRID replaced by Inside Lines and POWER.
  - Montenegro: the item said EPCG's board "had a management proposal to postpone" the 11 January meeting (Montenegro Business, unread). BGEN and N1 report that on 25 Dec the board, at the CEO's initiative, cancelled the meeting citing the project's complexity, will consider international consultants and gave no new date. Item, sources and Trend 2's sentence corrected.
  - Aksa: all facts confirmed (KAP 21 Dec, Aksa Yenilenebilir, Goldwind, all turbines, 120 MW, 115.7 MWh per the English KAP text, October 2027, value not disclosed). Its "why" said 17:00 to 19:00 hit the cap on 28 Dec; all sources give 14:00 onward. Fixed. Unread Sanayi Gazetesi replaced by Endeks24.
  - Signals: all 28 Dec figures confirmed (3,326.40; weighted 3,544.07; low 900.04 at 03:00; cap 14:00-19:00 hour starts per AA, the 14:00-20:00 band per Enerji Günlüğü, the same six hours, now written once). Dam hydro 26.3% on 26 Dec confirmed on Canlı Gaste. Unread Sözcü and Haberler.com links replaced by AA via Son Dakika.
- Synthesis: Trend 1 (eight items) gains the PJM backstop and says what the items alone do not: costs land on zones by large-load growth because PJM says it cannot charge the loads directly. Trends 2 (eight) and 3 (seven) hold. No trend rests on one item.
- Hard rules: no breach on the page, in notes/ or in today's commit message.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts here), no horizontal overflow, load at scrollY 0; dated week line visible on the first screen at both widths and opens the tab; 15 items on load, 25 after "Show older"; all 23 evidence links reach their item; at 375 no link, button or summary in the tab under 32 px. Charts unchanged. Heights: tab 4,855 px at 1280; full page 8,981 px at 375.
- Scores: clarity 4, synthesis 4, evidence 3 (an overstated target, a mislabelled cap, generation called load, a misreported board decision and five unread sources reached the draft), voice 4, design 4.
- Critic directives (26 Dec), still passing: 1 PJM "why" gives PJM's four drivers and the 6,061 MW fall; the week read is consistent with the tab and Trend 2 names the merchant counter-cases. 2 dated line under the hero (28 Dec = signals date) opens the tab; subtitle carries the date. 3 lede 56 words, "Our read" 4 times, numbers in each trend headline, no tap target under 32 px at 375. All three met; awaiting the critic's next judgement.
- Publish: yes.

## 2026-12-29 (daily review, Tuesday)
- Writer ran (06:48, 216f039): one new item (Italy FER X results), China NEA additions rolled off, Trend 2 gains Italy, week paragraph re-dated to 29 Dec, signals to 29 Dec, three headlines trimmed.
- Access: first fetches of cited URLs were refused by the permission gate; pages were then found by web search and read. Energia Oltre, Enerji Günlüğü (29 Dec), the Son Dakika 29 Dec price page, the Manşet Haber 27 Dec page and pv magazine (redirect loop) could not be read.
- Facts checked: Italy FER X via TaiyangNews (23 Dec), Energía Estratégica (23 Dec), now.solar (pv magazine copy), Rinnovabili lead (22 Dec) and Assolombarda (transitional round, Dec 2025); 29 Dec prices via AA on Foreks (28 Dec, 14:16); 27 Dec TEİAŞ data via AA on Canlı Gaste, Haberler.com and Son Dakika (28 Dec). Arithmetic rerun: 85,975.48 / 29 = 2,964.67; 3,348.16 / 3,326.40 = +0.65%; 84.80 / 35 = 2.42; 3,413.8 + 254.4 + 1,422.99 = 5,091.19 MW; days at the cap 16 listed.
- Errors and unsupported claims fixed:
  - Italy FER X: "Italy's first FER X auction" was wrong. It is the first round under the definitive FER X decree; a transitional FER X round was awarded in December 2025 (Assolombarda, TaiyangNews, Rinnovabili). Headline, text and Trend 2 corrected.
  - Italy FER X: "20-year tariffs" named the wrong instrument and rested on an unread page (Energia Oltre). Energía Estratégica: winners get bidirectional contracts for difference for 20 years. Reworded to two-way contracts for difference; Energia Oltre replaced by Energía Estratégica. "Onshore" dropped: no page read says it. All MW, project counts and prices confirmed (€61.386, €71.418, €84.799/MWh).
  - Signals: every figure confirmed (3,348.16; weighted 3,425.45; low 2,344.29 at 04:00 and 23:00; 4,500 at 09:00 and 17:00; dam hydro 23.2% on 27 Dec, second behind wind 26.1%; 938,483 / 903,572 MWh). The unread Enerji Günlüğü and Son Dakika price links were replaced by AA via Foreks; the unread Manşet Haber link by AA via Haberler.com.
- Synthesis: Trend 2 (nine items) holds; Italy adds a third European re-contracting route. Trends 1 (eight) and 3 (seven) unchanged. No trend rests on one item.
- Hard rules: no breach on the page, in notes/ or in today's commit message.
- Visual check at 1280 and 375 px: no JavaScript errors (only blocked Google Fonts), no horizontal overflow, dated week line (29 Dec = signals date) on the first screen at both widths and opens the tab; 15 items on load, 25 after "Show older"; filter works; all 24 evidence links reach their item; no overlapping chart labels; at 375 no link, button or summary in the tab under 32 px. Heights: tab 4,806 px at 1280; full page 8,967 px at 375.
- Scores: clarity 4, synthesis 4, evidence 3 (a false "first", a misnamed contract type and four unread sources), voice 4, design 4.
- Critic directives (26 Dec), all still passing: 1 PJM "why" and Trend 1 cite PJM's drivers and the 6,061 MW fall; the week read is consistent with the tab and Trend 2 names the merchant counter-cases. 2 dated line under the hero opens the tab. 3 lede 56 words, "Our read" 4 times, a number in each trend headline, tap targets at 375 pass. Awaiting the critic's next judgement.
- Publish: yes.
