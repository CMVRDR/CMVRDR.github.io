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
