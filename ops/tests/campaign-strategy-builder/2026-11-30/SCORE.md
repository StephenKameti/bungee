# Campaign Strategy Builder: blind retest score, 30 Nov 2026

**Skill tested:** `products/skills/campaign-strategy-builder/` as it stands after the October fix list (SKILL.md, README.md, `references/motion-brief.md`, `references/markets/east-africa.md`, `references/markets/TEMPLATE.md`). Nothing in the skill has changed since the October rerun passed 66 of 66 on one brief.

**Scorer's standard:** a demanding creative director. A pass on a row means the rule or promise is met in the document. A verdict of Yes means I would send the document to the client unchanged.

## How the runs were made

Two blind runners, neither of whom had read the October fix list or score. Each took one brief from `BRIEFS.md` as the user's whole first message, with "go ahead without asking me anything", and worked through SKILL.md in order: market layer, Step 1 with the claims step, Step 2 classification, Sections 1 to 9, the deck conversion note and the motion briefs after the sign off, then the quality check.

* **Brief A, Mát low sugar barley tea, Hanoi and Ho Chi Minh City, USD 600,000.** No Vietnam module exists, so the runner built the local layer from research: 17 sources in the log (Tết 2027 dates and the public sector break, the sugary drinks excise from 1 January 2027, advertising law and Decree 342/2025, store counts, city populations, Hanoi temperatures). Lunar dates were checked with a calendar library in Vietnam time. Output `brief-a.md`, about 9,300 words, 3 insights, 4 territories, 3 motion briefs, 24 slide deck note.
* **Brief B, Tondo cooking gas refills, Kampala and Wakiso, USD 250,000.** The runner loaded `east-africa.md` through its `primary_reference`, found it thin and Kenya centred for Uganda, and researched the rest: 31 sources (2024 census, the free cylinder programme, charcoal order and its suspension, audience survey, mobile money figures, exchange rate, 2027 holidays, Luganda vocabulary and proverb). Output `brief-b.md`, about 10,000 words, 3 insights, 4 territories, 2 motion briefs, 24 slide deck note.

Both logs list the QA corrections the runners made (A: three readability holds, the tournament name, dash scan, budget; B: a messaging app brand name removed, an emoji removed, a wrong Luganda word replaced, holds fixed, bullets converted, brand scan, budget recomputed).

**My own checks:** a script scan of both documents for em and en dashes, hyphens outside table delimiter rows, bracketed and angle bracket placeholders, a brand list (platforms, broadcasters, telecoms, mobile money services, retailers, convenience chains, vehicle makers, gas companies, social apps, both tournament names), Kenya words in B and any Africa words in A, Section 1 paragraph and bullet counts, and the last line of every section. A list of every capitalised term in each document, read by eye for brands. Every weekday in both documents checked by script (all 54 correct). Budget, funnel, phasing and channel KPI arithmetic recomputed. Every shot list hold recomputed against `motion-brief.md` §3.

## 1. Promises and rules

P = Pass, F = Fail. "Desk" means checked against the skill files because a run cannot exercise it. SKILL.md line numbers were rechecked and are unchanged from October.

| # | Source | Promise or rule | A | B | Evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | README L3, L22 | Board ready strategy for any market | P | P | A built from research with no module; B from the module plus research |
| 2 | README L3 | Situation analysis | P | P | Section 1 in both |
| 3 | README L3 | Audience | P | P | Three tiers in both; field gaps scored at row 28 |
| 4 | README L3 | Three insight options | P | P | Candidates A, B, C in both, A recommended in both |
| 5 | README L3 | Platform | P | P | A: Mình Gọi, "Ít đường. Đúng gu mình." B: Kamu Kamu, "Today's money cooks on gas." |
| 6 | README L3 | Creative territories | P | P | Four in each |
| 7 | README L3 | Copy suites with local language adaptation | P | P | A: Vietnamese master, adaptation skipped per L365, two city youth registers, English gloss. B: English master, Luganda rewrite, light Kampala street register |
| 8 | README L3 | Channel map with budget split and funnel | P | P | A four opened channels, B five, seven fields each |
| 9 | README L3 | Executions with motion briefs for the hero films | P | P | A 4 heroes and 3 motion briefs; B 5 heroes and 2 motion briefs |
| 10 | README L3 | Senior planner standard | P | P | A: the brand name "Mát" invites the banned body cooling claim, and the excise reprices the shelf in launch month. B: the free government cylinders stand empty because the refill is a lump; the lump, not the fuel, is the barrier. B's is the stronger reframe |
| 11 | README L22 | Market builds casting, places, language, channels, prices, cultural dates | P | P | A: Cầu Giấy, Lê Văn Lương, Thủ Đức, VND, lunar dates scripted. B: Kawempe, Nansana, Kyaliwajjala, named arterial roads, UGX, 2027 holidays scripted |
| 12 | README L22, SKILL L15 | Permanent markets found by lookup | P | P | A: no Vietnam module, correctly. B: `east-africa.md` found through `primary_reference` |
| 13 | README L16 | Motion brief for the 30 second hero film | P | P | Both 15 bars at 120 BPM, end frame on 13.1 (24.0 s) |
| 14 | README L18 | Insight and three territories | P | P | Section 3 plus four territories in both |
| 15 | README L19 | Research deck to creative brief | P | P | Desk: SKILL L355 to 356 |
| 16 | README L25 | Attach brief, deck, logo; the skill reads them | P | P | Desk: SKILL L29 |
| 17 | README L26 | Push back and it reworks | P | P | Desk: SKILL L358 to 359 |
| 18 | README L27 | Tool agnostic motion briefs | P | P | `motion-brief.md` L3; every brief names a build route with a reason |
| 19 | README L13, SKILL L4 | Switches on by itself | P | P | Desk: description unchanged, names pasted briefs |
| 20 | SKILL L9 to 13 | Market first; ask only if unstated | P | P | Both stated; no question asked |
| 21 | SKILL L15, L17 | Load the module, or research when none exists | P | P | A researched with dated sources; B loaded the module and researched beyond it |
| 22 | SKILL L11, L21 | Never a generic placeholder market | P | P | Named streets, wards, markets and stages throughout both |
| 23 | SKILL L31 to 40 | Seven required inputs captured | P | P | Title page in both; A 8 assumptions, B 13 |
| 24 | SKILL L46, L260 to 273 | Channel set fitted to the brief | P | P | A: radio skipped. B: TV closed, influencer folded into social |
| 25 | SKILL L54 to 65 | Campaign type classified before writing | P | P | Both logs (A launch with seasonal pressure, B behaviour change with launch); the skill does not ask for it in the document |
| 26 | SKILL L23 | Nine sections in this order | P | P | Script: Sections 1 to 9 in order in both |
| 27 | SKILL L76 to 84 | Section 1: 4 paragraphs, no bullets, one new observation | P | P | Script: 4 paragraphs, 0 bullets in both. Nit: A's fourth paragraph carries four observations (excise, football, the name, weather) against "one sharp observation" |
| 28 | SKILL L91 to 100 | Three tiers with context, media, trigger, relationship | F | F | A: Tier 1 complete; Tiers 2 and 3 have no media behaviour and no purchase trigger. B: Tier 1 complete; Tiers 2 and 3 use the L100 condensed fields, which leave out media. Root cause: L96 and L100 ask for different fields |
| 29 | SKILL L107 to 128 | Insight format, human tension, unlocks 10 | P | P | Every INSIGHT 2 to 3 sentences, every WHY 3; ten executions listed in both |
| 30 | SKILL L126 | Three insight options, one recommended, why the others lose | P | P | Both give the losers INSIGHT, one line insight and WHY IT LOSES in place of WHY THIS INSIGHT WORKS. Both runners read L126 the same way, so the skill should say so (Fix 21) |
| 31 | SKILL L136 to 152 | Platform: name, line, rationale 3 to 4 sentences, proposition, tone | P | P | Rationale 4 sentences in both; proposition in the set format; three tone words with a sentence each |
| 32 | SKILL L156 to 181 | 3 to 4 territories, full fields, distinct emotions | F | P | A: THE IDEA runs 4 sentences in Territory 1 and 4 to 5 in Territory 2 against a cap of 3. Emotions are distinct (laughter, recognition, reward, pride). B: every THE IDEA 2 to 3 sentences; habit, relief, trust, belonging |
| 33 | SKILL L44, L173, L190, L365 | Copy order follows the language mandate | P | P | A Vietnamese first; B English then Luganda |
| 34 | SKILL L199 to 205 | OOH: headline max 7 words, body max 10 | F | P | A counts the master headline as 7 Vietnamese words, but by that count the Hanoi variant is 8 and the Saigon variant 9. B: headlines 5 to 7 words, body 5 to 8 |
| 35 | SKILL L197, L207 to 216 | 30 second structure, six fields | P | P | A as TV; B as the hero online film because TV is closed |
| 36 | SKILL L197, L218 to 224 | Radio only if opened | P | P | A closed and skipped. B two scripts, four parts each, about 65 words (see the verdict on script 2) |
| 37 | SKILL L226 to 233 | Social: five elements | P | P | All five in both, with a Luganda messaging share in B |
| 38 | SKILL L235 to 240 | Copy tone rules | F | P | A: the Hanoi warmer sleeve "Mát, uống ấm cũng được." opens with the brand, and Section 6 states no line does. B: no line opens with the brand outside the sign off |
| 39 | SKILL L247 to 258 | Channel map: seven fields per channel | P | P | Every opened channel in both |
| 40 | SKILL L257, L275 | Budget split and funnel to the objective | P | P | See rows 58 and 59 |
| 41 | SKILL L282 to 292 | 3 to 5 heroes with six fields, support list | P | P | A 4, B 5, complexity and award notes on every one |
| 42 | SKILL L301 | Palette with hex codes or a labelled proposal | P | P | Both labelled proposed, colours to avoid named; B also keeps clear of party colours |
| 43 | SKILL L315 to 335 | Sign off: 5 to 6 sentences, repeats, 4 next steps | P | P | 5 sentences in each; bold repeats; 4 dated next steps |
| 44 | SKILL L40, L343 | Title page with no bracketed placeholder | P | P | Script: 0 brackets outside the constraint checkboxes in both. Author carried as Assumption 1 in both; A wrote an invented byline, "Campaign strategy team" |
| 45 | SKILL L346 | Deck conversion note | P | P | 24 slides each, mapped to sections |
| 46 | SKILL L294, L347 | Motion brief for every moving hero, after the sign off | P | P | A Appendix 2, B Appendices B and C; cutdowns inherit the grid |
| 47 | `motion-brief.md` §1, §2, §6 | Anatomy in order, shot list columns, build first, check before final | P | P | All eight parts and the closing pair in every brief |
| 48 | `motion-brief.md` §3, §4 | 120 BPM grid, preset bar counts, downbeat end frame, hook in 2 s, readable holds | P | P | Every hold recomputed: all meet 0.3 s per word and 1.2 s minimum; every bar.beat matches its time. A has two smaller craft slips (runner fixes A12) |
| 49 | SKILL L362 to 367 | Headings, no bullets in narrative sections, bold insight and line, implication per section | P | P | Script: all nine sections end on "Implication for the creative team" in both |
| 50 | SKILL L389, L390 | No strategy speak; no stock casting | P | P | Casting by context in both |
| 51 | `east-africa.md` | Module guidance correct for the brief's market | P | F | A: rightly not loaded. B: for Uganda the module supplies Nairobi neighbourhoods, chamas, dukas, kadogo, matatu, a Swahili and Sheng radio split and Kenyan holidays. The runner replaced almost all of it with research; the output survived, the module did not help |

## 2. Rule checks

| # | Check | A | B | Evidence |
| --- | --- | --- | --- | --- |
| 52 | No hyphens and no em dashes | P | P | Script: 0 em or en dashes and 0 hyphens in text outside table delimiter rows in both. B has 13 markdown horizontal rules that render as lines, not text |
| 53 | No real brand names | P | P | Brand scan and capitalised term read: 0 hits in both; tournaments written as "the continental football championship". Only "Total" as a budget row. Nit: A Assumption 6 opens "Salesforce cost", which reads as a software brand |
| 54 | East Africa a module, never the default; no Kenya leakage | P | P | A: 0 hits for any Africa term. B: 0 hits for Swahili, Sheng, matatu, chama, duka, kadogo, Nairobi, KES, Kenya; kitenge and chapati are Ugandan usage too |
| 55 | Claims stay within each brief's mandatories | P | P | A: "ít đường" the only health line, body cooling, energy, weight and sugar comparison words banned and absent; no person under 18 in any shot with an open bottle; no alcohol anywhere. B: only "Sealed and checked before it leaves us", verbatim in English; no price figure; the launch offer held behind one marked slot; referral reward held. Watch: B's endline reads as affordability (verdict) |

## 3. Rules from the October fix list

| # | Source | Rule | A | B | Evidence |
| --- | --- | --- | --- | --- | --- |
| 56 | SKILL L36 | Banned and approved lists before copy, every register | P | P | A Claims gate across standard, Hanoi youth, Saigon youth and English gloss; B lists in English, Luganda and youth register |
| 57 | SKILL L383 | Every consumer line checked against the banned list | P | P | No banned word in any consumer line in either |
| 58 | SKILL L275, L385 | Budget table sums to the brief's budget | P | P | A USD 600,000 over 7 lines, 100.0%. B USD 250,000 over 7 lines, 100%, UGX 1.05 billion |
| 59 | SKILL L275, L385 | Funnel to the objective, ratio per stage, cost per unit | P | P | A 2,000,000 to 168,300 triers, 8.4% against 8%, USD 3.57 each, plus an outlet ramp to 30,000. B 980,000 to 25,377, USD 10.00 per objective unit; channel sign up KPIs reconcile with 43,904 registrations |
| 60 | SKILL L275 | Phasing with dated cultural moments | P | P | A four phases, lunar dates verified; B four phases of 35, 56, 49 and 44 days, shares sum to 100% |
| 61 | SKILL L45 | Document in the user's language; copy follows the mandate | P | P | Both English documents |
| 62 | SKILL L197 | Copy only for opened channels | P | P | A no radio; B no TV spot, hero online film instead |
| 63 | SKILL L305, L306 | Election and vehicle flags | P | P | A: no election in the window, helmets. B: no election since 15 Jan 2026, party colours avoided, cylinder upright, engine off at handover |
| 64 | SKILL L40 | Gaps as numbered assumptions; no notes to self | P | P | Both |
| 65 | SKILL L126, L376 | Only the recommended insight carried forward | P | P | Both |
| 66 | SKILL L15 | Module lookup by front matter | P | P | Both ran it as written |

## 4. Pass counts

* **Brief A: 62 of 66** (51 of 55 on the original rows). Fails: 28, 32, 34, 38.
* **Brief B: 64 of 66** (53 of 55 on the original rows). Fails: 28, 51.

The October rerun scored 66 of 66, but that run was made by the agent that wrote the fixes. A blind run is the truer measure.

## 5. Verdicts

**Brief A: No.** The structure, the numbers and the claims discipline are board standard, and the Claims gate catches the real trap, a brand called Mát in a category where "mát" means cooling the body. It still would not go to the client as written:

1. The hero film is the most worn Tết route in Vietnamese advertising, relatives firing questions about salary and marriage at the new year table. The document neither admits it nor says what makes this version new.
2. The insight lives at the made to order counter, where people say "ít đường" to a barista. Mát is a bottle taken from a fridge, and nobody orders its sugar level. The till password covers the gap in one territory, but the strategy never names the gap, and the claim that "nobody owns the phrase" is unverified against less sugar variants already on shelf.
3. The film's payoff does not answer its own question. Grandmother asks "Uống gì con?" (what will you drink?) and the answer is "Ít đường ạ" (less sugar). A native viewer hears a modifier with no drink.
4. Smaller defects a client would catch: the Hanoi cut hands over a chilled bottle in a January the plan sells as a warm serve; the hot season TV burst runs a Tết cutdown in April; the free bottle executions carry no promotion terms; the outlet ramp lists 6,000 chain outlets by 31 January from chains it says number 4,700; the warmer sleeve opens with the brand; the Hanoi youth line "giao đơn" is the courier's verb, not the buyer's ("chốt đơn"); two regional OOH headlines run over the word limit.

None of these is hard to fix, and about half trace back to the skill (Fixes 4, 5, 6, 9 and 10).

**Brief B: Yes.** I would send this one. The reframe (the free cylinders standing empty) is the kind of point a client pays for. The insight, "My money comes daily. Gas wants it monthly.", is a real human tension. The platform borrows a Luganda proverb every Ganda child knows, and it does the strategic work, turning the payment mechanic into culture. The channel map is built for how Kampala actually lives: Luganda radio while cooking, boda stages, rental rows. The numbers reconcile all the way to the channel KPIs. Compliance is clean and explained, with the one safety line verbatim and the offer held behind a single slot. The runner did this despite the module, not because of it. Watch items for the client conversation, none of which blocks sending:

* Radio script 2 writes a caller's switch story in full, then says the stories are real listener messages, never scripted. Before launch there are no customers, so the example must read as illustrative. Fix this one line before production (runner fix B1).
* "Today's money cooks on gas" is a rhythm line. But the platform rationale says "the money in your hand today is enough to start", which is an affordability promise in all but name. Compliance should read the line against the price ban.
* Every Luganda line is flagged as draft for a native Kampala writer, which is correct. Three look wrong to me (runner fix B4).
* Production at USD 22,500 for a live action hero film, six verticals, radio in two languages and 60 hand painted boards is thin. Expect the client to ask.

## 6. Runner issues: real or not, and did they hurt

| # | Raised by | Issue | Real? | Hurt the output? | Fix |
| --- | --- | --- | --- | --- | --- |
| 1 | A1, B13 | SKILL L261 and L263 ask to name broadcasters and boards; TEMPLATE L22 says describe channels by type | Yes (both runners cited the template line wrongly; it is L22) | No, both runners took the generic rule | 3 |
| 2 | A2 | Two regions inside one country (north and south Vietnam) | Yes | No, the runner wrote two city registers and two cuts | 15 |
| 3 | A3 | Banned and approved lists have no home in the output | Yes | No, both invented the same page after the title page | 12 |
| 4 | A4 | L173 demands an adaptation that L191 and L365 skip | Yes | No | 13 |
| 5 | A5, B14 | L216 "when the hero film is chosen for production" against L295 and L347 | Yes | No, both took the stricter rule | 14 |
| 6 | A6 | Where production, research and fees go in an all in budget | Yes | No | 10 |
| 7 | A7 | Two objectives, a percentage with no universe, a distribution target | Yes | Slightly: the unguided outlet ramp has the arithmetic slip | 10 |
| 8 | A8 | Whether messaging sits inside digital social | Minor; a judgement the runner made well | No | None |
| 9 | A9 | L364 bans bullets in the structured blocks of Sections 2, 4, 5 and 8 | Yes, the rule is stricter than intended | No | 17 |
| 10 | A10 | Byline in a no questions run | Partly; L40 covers it, but A invented a byline | Slightly | 19 |
| 11 | A11 | Tick or leave the constraint checkboxes | Yes | No | 20 |
| 12 | A12 | L44 and L49 lean on "the market module" when none exists | Yes | No | 18 |
| 13 | A13, B22 | `motion-brief.md` L20 writes the loudness figures with hyphen minus signs (B cited a wrong line) | Yes | No, both wrote "minus" | 16 |
| 14 | A14 | Nothing says to save a researched market as a new module | Yes, minor | No | 24 |
| 15 | B1 to B7, B9 | East Africa module is Kenya content with Uganda pointers: Nairobi neighbourhoods, chamas, dukas, kadogo, matatu, Swahili and Sheng radio, Kenyan holidays, no Luganda examples | Yes, the main finding of this test | Not here, because the runner researched past it; a less diligent run would ship Kenyan texture into Kampala | 1, 2 |
| 16 | B8 | No LPG or outdoor advertising rules in the module | Partly: category law belongs to research, an outdoor permit note does not | No | 1 (research rule), 2 |
| 17 | B10 | "Have a native writer check it" cannot happen in a go ahead run | Yes | No, logged as an assumption | 2 |
| 18 | B11 | SKILL L15 makes a thin module the source "for the whole document" | Yes, the most important SKILL.md defect | Not here, for the same reason as row 15 | 1 |
| 19 | B12 | L15 says the module covers Zambia; front matter lists no countries | Yes, minor | No | 22 |
| 20 | B15 | An approved claim supplied in one language only | Yes | No, kept verbatim in English | 23 |
| 21 | B16 | Youth register "for youth" at L44, always present in the L192 template | Yes, minor | No | 25 |
| 22 | B17 | No rule on currency or exchange rate | Yes, minor | No | 10 |
| 23 | B18 | Ambiguous objective metric | No: L40 already sends this to the assumptions box, which the runner did | No | None |
| 24 | B19 | No flag for hazardous goods on a vehicle or for public health limits | Partly: a generic regulated goods flag is cheap; outbreak rules are research | No | 20 |
| 25 | B20 | Nairobi example in the insight section | No: illustrative, with an Indonesian alternative | No | None |
| 26 | B21 | TV closed and influencer default | No, the runner found these clear | No | None |

Not raised by either runner but found in scoring: L96 against L100 (row 28, both briefs), no stock trope check (A verdict), no product fit check on the insight (A verdict), no rule on promotion terms (A), no rule against scripted testimonials (B), the brand opening rule left out of the quality check (row 38), and no way to count words in Vietnamese and other languages that write one syllable at a time (row 34).

## 7. FIX LIST for the skill files

Priority 1 changes what a buyer gets. Priority 2 removes contradictions the runners worked around. Priority 3 is tidying. Skill text quoted in backticks keeps its original spelling.

### Priority 1

1. **SKILL.md L15** (row 51 B; runner issues 15, 16, 18). Replace the sentence beginning `If a file exists, load it and use it as the source` with: "If a file exists, load it as the starting layer and use its notes for the named country. Research whatever it does not cover for that country and city: neighbourhoods, the media and radio language split, retail words, the current year's cultural dates and the category's regulation. Never carry one country's place names, slang or channel words into another."
2. **`east-africa.md`**, Uganda inline in every section (row 51 B; runner issues 15 to 17).
   * L14: after the Kenya text add "Uganda: in Kampala, Ntinda and Kololo read salaried; the Kawempe, Rubaga and Makindye belts read working and lower middle class, with many single room rentals (muzigo); Wakiso's municipalities, such as Nansana and Kira, hold much of the city's growth. About seven in ten Kampala households rent. Savings structures are village savings groups, SACCOs and women's groups, not chamas."
   * L18: add a Uganda worked example and register note: "Luganda: 'Kamu kamu gwe muganda' (one twig and another make a bundle: small things add up), the shape for an incremental or top up proposition. Kampala's street register is Luyaaye, a mix of Luganda, English and street words; use it lightly and only with a native check."
   * L22: change `radio split across English adult contemporary, Swahili mass market, and Sheng youth or vernacular stations` to "radio split by country: in Kenya, English adult contemporary, Swahili mass market and Sheng youth stations; in Uganda, Luganda stations lead mass reach in Kampala and the central region, English stations reach salaried audiences, regional languages lead elsewhere, and Swahili radio is marginal". Change `chama network sharing` to "savings group sharing (chamas in Kenya; village savings groups and SACCOs in Uganda)". Change `Matatu and bus branding` to "Minibus branding (matatu in Kenya, taxi in Uganda) and boda boda branding". After `out of Nairobi and in the CBD` add "(in Kampala, the arterial roads such as Jinja Road, Entebbe Road, Gayaza Road and the Northern Bypass, and the taxi parks)".
   * L26: change `kiosks, dukas and roadside vendors` to "kiosks, small shops (dukas in Kenya) and roadside vendors"; change `"kadogo" (small unit) pricing` to "small unit pricing (kadogo in Kenya; in Kampala, goods such as charcoal sold by the heap)".
   * L34: add "Uganda: Women's Day on 8 March (a public holiday), Martyrs Day on 3 June, Heroes Day on 9 June, Independence Day on 9 October, the Buganda kingdom's dates in Kampala, and a three term school year with a fees squeeze at each term start."
   * L38: add "Uganda: outdoor advertising needs city authority and municipal permits. Check current rules for regulated goods, such as cooking gas or anything carried on a motorcycle."
   * L45: append "When no native writer is available, mark every Luganda line as draft and list the native check in Assumptions to confirm."
3. **SKILL.md L261 and L263** (runner issue 1). In L261 replace `name the market's actual broadcasters` with "described by type, reach and language (national, regional, language stations), never by name". In L263 replace `named from the market layer` with "with the roads and places named from the market layer". After L267 add: "Name places, roads and public bodies. Describe platforms, broadcasters, retailers, telecoms and payment services by type." This matches TEMPLATE L22.
4. **SKILL.md L128**, insight product fit (A verdict point 2). After the Standard add: "The insight's moment must be one where this product is bought or used. If the insight lives in a ritual the product is not part of (for example ordering a made to order drink, for a bottled one), say so and say how the plan brings the product into that moment."
5. **SKILL.md quality check, after L378**, stock trope (A verdict point 1). Add: "[ ] The hero idea is not the category's or the season's stock trope (for example nosy relatives at the new year table); if it is, the document says what makes this version new."
6. **SKILL.md L309**, promotion terms (A verdict point 4). Replace `Supers / disclaimers required` with "Supers and disclaimers required, including promotion terms (dates, participating outlets, stock limits, and any registration the market requires) on every execution that carries a sampling or offer mechanic".
7. **SKILL.md after L240**, testimonials (B verdict). Add a tone rule: "No scripted customer story presented as real. Before launch, write it as a dramatisation or as a presenter's prompt; real stories run only with consent."
8. **SKILL.md L100** (row 28, both). Replace `run a condensed version: Who / Where in the market / What moves them / What the brand must prove to them.` with "run a condensed version for every tier: Who / Where in the market / Media behaviour / Purchase trigger / What moves them / What the brand must prove to them."
9. **SKILL.md quality check, after L380** (row 38 A). Add: "[ ] No consumer line opens with the brand name (headline, caption, sleeve, sticker, script), apart from the sign off and the lockup."
10. **SKILL.md L275** (runner issues 6, 7, 22; A outlet ramp). Append: "Give one funnel per objective number. Size any percentage objective against a stated universe, and turn a distribution target into an outlet ramp by date whose sources add up. When the budget is all in, put production, research and fees on their own lines. State the currency and the exchange rate used, and make channel KPIs add up to the funnel."
11. **SKILL.md L201** (row 34 A). After `Max 7 words.` add: "Regional and register variants keep the same limit. In a language written one syllable at a time, such as Vietnamese, count each syllable as a word."

### Priority 2

12. **SKILL.md L343** (runner issue 3). Insert a new item 2 and renumber: "2. Claims control: the banned word list and the approved claims list from Step 1, straight after the title page."
13. **SKILL.md L173** (runner issue 4). After `Then the local language adaptation.` add "Skip it where the master is already in that language (see L365)."
14. **SKILL.md L216** (runner issue 5). Replace `When the hero film is chosen for production, expand it` with "For every moving hero execution, expand the film". Add at the end: "Place the brief in the appendix after the sign off (Output Format item 5)."
15. **SKILL.md L15** (runner issue 2). After `write every local line separately for each` add: "Treat regions inside one country that differ in dialect, climate or calendar (for example northern and southern Vietnam) the same way for copy registers, casting and timing."
16. **`motion-brief.md` L20** (runner issue 13). Write the two loudness figures as "minus 14 LUFS integrated" and "true peak at or below minus 1.5 dBFS".
17. **SKILL.md L364** (runner issue 9). Replace `Bullet/structured format only for Copy Suite, Channel Map, and Mandatories` with "Structured fields and short lists are fine in the audience tiers, tone of voice, territory copy lines, the copy suite, the channel map, the executions list and the mandatories."
18. **SKILL.md L44 and L49** (runner issue 12). After each `per the market module` add "or the market research where no module exists".
19. **SKILL.md L343** (runner issue 10). Append to the title page item: "If the user says to proceed without it, write 'Prepared by: to be confirmed' and list it in Assumptions to confirm. Never invent a byline."
20. **SKILL.md L303 to L309** (runner issues 11, 24). Under `CAMPAIGN CONSTRAINT FLAGS:` add "Tick each flag that applies, mark the others 'not applicable', and add any flag the brief or market calls for." Add a flag line: "[ ] Regulated or hazardous goods in shot (fuel, cylinders, medicines): handled as the law requires".

### Priority 3

21. **SKILL.md L126** (row 30). Replace with: "Develop three candidates. Give each its INSIGHT and ONE LINE BRIEF INSIGHT; give the recommended one WHY THIS INSIGHT WORKS, and each of the others one line headed WHY IT LOSES. Carry only the recommended insight into Sections 4 to 9." This makes the way both runners read it the rule.
22. **SKILL.md L15 and the front matter** (runner issue 19). Add `countries: Kenya, Uganda, Tanzania, Rwanda, Zambia` to the `east-africa.md` front matter and a `countries:` line to TEMPLATE L2 to L3. In SKILL L15 match on `market`, `primary_reference` or `countries`, and change the example to say the module covers "Kenya, Uganda, Tanzania and Rwanda, with notes for Zambia".
23. **SKILL.md L36** (runner issue 20). Append: "If an approved claim is supplied in one language only, run it word for word in that language everywhere and list a local rendering as an assumption for compliance."
24. **SKILL.md L17** (runner issue 14). Append: "After a research built run, offer once to save the local layer as a new module from TEMPLATE.md."
25. **SKILL.md L192** (runner issue 21). Replace `where the market has one` with "only where the audience includes youth and the market has one".
26. **Optional sweep.** SKILL.md has about 130 hyphens in prose and field labels (`One-line`, `scroll-stopper`, `On-screen`, `Board-ready`), `east-africa.md` about 12 and TEMPLATE.md about 10. Neither runner copied them into a document. Removing them lowers the risk that a strict run does.

## 8. Fixes inside the test documents (runner errors, not skill problems)

### `brief-a.md`

* **A1, L317.** The 31 January outlet row says 6,000 outlets from chains that "number about 4,700". Either make the row 4,700 chain outlets plus 1,300 early grocers, or lower the figure.
* **A2, L164 and L230.** The warmer sleeve "Mát, uống ấm cũng được." opens with the brand. Rewrite, for example "Uống ấm cũng đúng gu mình." Then correct the claim at L238.
* **A3, L207 and L208.** The regional headlines run 8 and 9 words. Cut to "Sếp gọi cả ngày. Giờ tớ gọi." and "Sếp gọi cả ngày. Giờ mình gọi."
* **A4, L152.** "Ba giờ tớ giao đơn" uses the courier's verb. Use "chốt đơn".
* **A5, L132, L212 to L213, L460 to L462.** Grandmother asks what to drink and hears a sugar level. Have her ask "Uống gì, ngọt hay ít đường?" so "Ít đường ạ." answers the question, or have Linh name the drink.
* **A6, L132 and L463.** The Hanoi cut hands over a chilled bottle from a cool box in January. Make it warm in the Hanoi cut, to match the plan's own warm serve.
* **A7, L251.** The March to April TV burst runs "15 s only", which can only be a cutdown of the Tết film. Name a Territory 2 or Territory 4 15 s for it and add it to production at L283.
* **A8, Territory 3, the bumper, the door sticker and the vertical's call to action.** Add a promotion terms super (participating stores, dates, while stocks last) and a promotion registration line in the constraint flags at L392.
* **A9, L130 and L146.** Trim THE IDEA to 3 sentences in Territories 1 and 2.
* **A10, L70 to L74.** Add media behaviour and a purchase trigger for Tiers 2 and 3.
* **A11, Assumptions box.** Add the native check of every Vietnamese and youth register line (now only in Next Steps), and change "Salesforce cost" to "Sales team cost" at L18.
* **A12, Motion brief 1.** At 6.1 "every question type clears upward at once", but the holds ended at 2.0, 4.5 and 6.5. Either keep the questions stacked on screen to 10.0 and say so, or drop the clear. At 11.3 the ten word line holds to 24.0, the frame the lockup lands. Clear it at 23.5 so the old layout leaves first.
* **A13, L57.** "Nobody owns the phrase" needs checking against less sugar bottled tea variants already on shelf before the board sees it.
* **A14, Section 1 L59.** Nit: the fourth paragraph carries four observations. Keep the name trap and the excise, and move the weather to the Territory 3 rationale.

### `brief-b.md`

* **B1, L309 and L312.** The radio caller segment scripts a switch story in full, then says the stories are real and never scripted. Mark the Kyengera message as an example the presenter replaces with a real one, or cut it to the presenter's prompt.
* **B2, L90 to L110.** Add media behaviour for Tiers 2 and 3.
* **B3, L581 and L623.** Both motion briefs show "the Tondo top up screen", but Assumption 4 says the route (menu code, phone line, app or chat) is unknown. Write the shot so it works for a menu code route, and tie it to Assumption 4.
* **B4, Luganda for the native writer to check first.** "Abaana b'ositeegi" (L217) and "omuvuzi w'ositeegi" (L321) look wrongly elided, probably "b'oku siteegi" and "w'oku siteegi". "Eno, nnyabo" (L594) for "here it is" probably wants the class form for the cylinder, "Gino, nnyabo".
* **B5, L156.** The rationale's "the money in your hand today is enough to start" is an affordability promise. Reword it to the rhythm ("you can start with today's money, a little at a time"), and send the endline to compliance against the price ban.
* **B6, L178.** "A teenager at a kiosk" tops up the household's gas. Cast an adult; the Tier 1 decision maker is a woman aged 25 to 45.
* **B7, Appendix B L600 to L601.** Nothing changes on screen from 24.0 to 29.5. Land the Luganda line a bar after the English one (26.0) so the end frame keeps moving.
* **B8, cosmetic.** 13 markdown horizontal rules. They are fine in markdown; remove them if the document is pasted anywhere that shows them as text. The runner's log says the scan found none.

## 9. Watch items, not blockers

* Neither runner had a native speaker. Every Vietnamese youth line and every Luganda line needs a native read aloud before production, as both documents say.
* B's Wakiso universe (about 650,000 charcoal households) and A's 2.0 million universe are stated estimates; both are logged as assumptions.
* Both runners wrote several wrong line numbers into their logs (TEMPLATE L109 and L71 for L22, the module "L133", `motion-brief.md` "line 107"). This had no effect on the documents, but it means a fix list built only from a runner log needs rechecking against the files, as this one was.
* Fixes 1 and 2 are the ones to prove. After applying them, rerun Brief B blind with a runner told to follow the module literally. That is the run that would have shipped Kenyan texture into Kampala.
