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
