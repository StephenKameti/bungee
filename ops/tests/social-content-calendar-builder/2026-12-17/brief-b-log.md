# Brief B run log: Jjuuni, Kampala and Wakiso, February 2027

Run date: Thu 17 Dec 2026. Acting as Claude with the social content calendar builder skill loaded. The client said go ahead without asking, so no questions were asked. Assumptions are listed below.

## Outputs

- `brief-b.html`: the deliverable, one self contained HTML file (tabs, copy buttons, light and dark). Rendered in headless Chrome at 390 px in both schemes: page width stayed at 390 px on the Overview, Week 1 and Week 3 tabs, so no sideways scroll.
- `brief-b.md`: the same content as Markdown.
- Both are generated from one data file by a build script kept in the session scratchpad (not in the repo). The script also checks caption word counts, hashtag counts, story word counts, motion hold times and broadcast length. The final run passed every check.

## Files loaded

1. `skill/SKILL.md`, read in full.
2. `skill/references/markets/east-africa.md`: the market module (Uganda lines used).
3. `skill/references/markets/east-africa-calendar.md`: February section and the Uganda month guide.
4. `skill/references/global-cultural-moments.md`: moveable faith dates (Ramadan, Lent).
5. `skill/references/motion-brief.md`: motion brief method, readability law, presets.
6. Not loaded: `skill/references/markets/TEMPLATE.md`. A module exists for Uganda, so the template was not needed.
7. `ops/tests/social-content-calendar-builder/2026-12-17/BRIEFS.md`: Brief B only. Nothing else under `ops/` was opened.

## Web calls (in order)

Results are as returned by the tools. "Opened" means fetched and read.

### School calendar and public holidays (the official calendars rule)
| # | Call | Result |
|---|---|---|
| 1 | Search: Uganda 2027 school calendar term one opening date Ministry of Education | Only 2026 results (2026 term opened 10 Feb 2026). |
| 2 | Search: Uganda public holidays 2027 list gazette | Lists from officeholidays, qppstudio, calendarlabs. |
| 3 | Search: Ramadan 2027 start date Uganda Muslim Supreme Council | Gulf News, Khaleej Times, HalalTrip, plus 2026 Nile Post items. |
| 4 | Search (extended): "2027" school calendar Uganda term one February 2027 reopen | Monitor, Pulse Uganda, Nile Post, Campus Bee, UG Bulletin, Sanyu FM: 2027 calendar released, schools open 1 Feb. Also a PesaCheck item: FALSE that schools reopen in April 2027. |
| 5 | Opened officeholidays.com Uganda 2027 | Feb: Tue 16 Feb Archbishop Janani Luwum Day. Also Tue 9 Mar Eid al Fitr (estimate), Mon 8 Mar Women's Day, Fri 26 Mar Good Friday, Mon 29 Mar Easter Monday. Weekend holidays not moved. |
| 6 | Opened Khaleej Times (11 Dec 2026) | Ramadan 2027 expected Mon 8 Feb (UAE). |
| 7 | Opened Monitor: ministry releases 2027 calendar | Page gave no term dates (only school hours 8:00 am to 4:30 pm). |
| 8 | Opened Pulse Uganda (1 Dec 2026) | Term I 1 Feb to 30 Apr; Term II 24 May to 20 Aug; Term III 13 Sep to 3 Dec. S1 placement 28 to 29 Jan, S1 report 15 Feb. S5 placement 11 to 12 Feb, S5 report 22 Feb. |
| 9 | Opened Nile Post (1 Dec 2026) | Same term dates. Calendar issued 23 Nov 2026. |
| 10 | Search: education.go.ug 2027 school calendar circular | No ministry PDF for 2027 found. |
| 11 | Search: Janani Luwum Day 2027 50th anniversary | Only 2026 (49th) coverage. No 2027 plans published yet. |
| 12 | Search: UCE PLE 2026 results release date | 2025 PLE results came out late Jan 2026 and 2025 UCE results on Fri 13 Feb 2026. No 2026 dates announced. |
| 13 | Opened education.go.ug/category/news | Ministry news page. Latest item 26 Oct 2026. No 2027 calendar listed. |
| 14 | Opened Campus Bee (1 Dec 2026) | Confirms term, S1 and S5 dates. |

Result: the 2027 dates come from three national outlets. The ministry's own circular was not found on its site. This is listed under Open items.

### Faith dates
| # | Call | Result |
|---|---|---|
| 15 | Opened HalalTrip Kampala Ramadan 2027 | Expected start Mon 8 Feb, subject to sighting. Iftar 19:07 in the first week, 19:05 by 28 Feb. Suhoor ends 05:49 to 05:50. Eid expected Tue 9 Mar. |
| 16 | Opened Nile Post (17 Feb 2026) | The UMSC announces the start from Old Kampala. This confirms the announcement process. |
| 17 | Search: Ash Wednesday 2027 | Wed 10 Feb 2027 (Wayne State events listing, calendardate). Matches the global moments file. |

### Sensitive subjects (rule: two reports in 60 days, one in the last 14, plus one search for a relief date)
| # | Call | Result |
|---|---|---|
| 18 | Search (extended): Kampala power outage load shedding December 2026 | Observer (Aug 2026), Monitor UEDCL items. |
| 19 | Search (extended): Kampala water shortage NWSC December 2026 | AllAfrica 10 Dec, UBC 7 Dec, Nile Post, Observer, ChimpReports. |
| 20 | Search (extended): Owino Kalerwe Nakasero market news Nov to Dec 2026 | Nothing recent and relevant. |
| 21 | Search (extended): Uganda millet sorghum maize flour prices December 2026 | Monitor rising prices, SoftPower inflation. |
| 22 | Opened AllAfrica / Nile Post (9 Dec 2026) | Water: Mutungo, Luzira, Butabika, Kirombe short. Katosi interconnection works. No end date. **(Within 14 days)** |
| 23 | Opened UBC (7 Dec 2026) | Water: interconnection works disrupt Seeta, Namanve, Bweyogerere, Kireka, Bugolobi, Bukoto, Kisaasi, Kyanja, Kulambiro, Kiwatule, Najjera, Naalya, Kamwokya, Kyebando and parts of Matugga. No end date. **(Within 14 days)** |
| 24 | Opened Nile Post (6 Nov 2026) | Water: K-FLOWS programme runs Nov 2026 to Apr 2027 (relief date). Package 2B due Aug 2027. Areas include Rubaga, Lungujja, Makindye, Nateete, Busega, Bulenga, Kakiri, Nansana. |
| 25 | Opened Observer (11 Nov 2026) | Water: more than five million customers. Full fix around Jun to Jul 2027. |
| 26 | Opened Monitor "rising prices leave low income Ugandans struggling" | No date on page (probably late Oct 2026). Maize flour, beans and charcoal up. Not used as a dated source. |
| 27 | Opened SoftPower (30 Nov 2026) | UBOS Nov inflation 7.2%, food crops up 17.5%, maize flour up 12.5% (Shs3,112/kg). |
| 28 | Opened Observer loadshedding (5 Aug 2026) | Too old. Not used. |
| 29 | Search (extended): charcoal ban Kampala prices Nov 2026 | Results from mid Oct 2026. |
| 30 | Search (extended): UEDCL outages Kampala Wakiso Nov 2026 | Pulse Uganda 23 Nov, Radio Sapientia 11 Nov, Monitor items. |
| 31 | Search (extended): Uganda fuel prices December 2026 | globalpetrolprices 7 and 14 Dec, Monitor. Not opened, because diesel was already covered in #27. |
| 32 | Opened AllAfrica charcoal (14 Oct 2026) | Restriction covers northern regions only. A Makindye trader says prices keep rising. 64 days old, so outside the 60 day window. |
| 33 | Opened Examiner charcoal (14 Oct 2026) | The Speaker suspended enforcement pending a 21 Oct government report. Outside the window. |
| 34 | Opened Monitor charcoal crackdown | Undated. Not used. |
| 35 | Opened Pulse Uganda (23 Nov 2026) | Power: up to 10 hours of intermittent supply on 24 Nov for Kololo, Naguru, Bukoto, Lugogo, Namuwongo and nearby areas. |
| 36 | Opened Monitor "darkness returns" | Undated (probably spring 2026). Not used. |
| 37 | Opened Radio Sapientia (11 Nov 2026) | Power: govt promised vandalism linked outages would end by end of Nov 2026 (relief date). |
| 38 | Search: Kampala power cut UEDCL notice December 2026 | Nothing dated in December. |
| 39 | Search: Uganda inflation December 2026 UBOS | Monitor 7.2% item, EPRC blog. |
| 40 | Opened Monitor "power cuts to ease in six months" | Undated. Not used. |
| 41 | Opened Monitor "high food prices ... 7.2 per cent" | **FAILED**: robots_disallowed. |
| 42 | Opened EPRC (16 Dec 2026) | Low income Kampala households had 8.8% inflation in Nov. Warns of a January fees and rent squeeze. **(Within 14 days)** |
| 43 | Search: charcoal prices Kampala December 2026 | Only older items. |
| 44 | Search: Bank of Uganda outlook 2027 (the relief date search for prices) | Found BoU holding the rate at 12%. |
| 45 | Search: Kampala Wakiso outage December 2026 UEDCL planned shutdown | No December item. |
| 46 | Opened Monitor "Dear UEDCL" | **FAILED**: robots_disallowed. |
| 47 | Opened AllAfrica BoU (9 Nov 2026) | Headline inflation projected at 7.5 to 8% over 12 months. No easing date. |

Results by subject:
- **Water:** passes the rule (4 reports, 2 within 14 days, relief date found).
- **Prices:** passes (SoftPower 30 Nov, EPRC 16 Dec, BoU 9 Nov; no relief date announced).
- **Power:** two reports within 60 days but **none within 14 days**. It is not stated as current fact and is listed under Open items.
- **Charcoal:** no usable source inside 60 days. It is kept out of copy and pictures and listed under Open items.
- **Floods:** not searched. February is dry season in Kampala and none of the searches surfaced floods. This is a judgement call, and it is a gap.
- **Safety:** not searched as a separate subject. The markets search (#20) found nothing recent. This is also a gap.

### Places, language, pay rhythm, sport, hashtags
| # | Call | Result |
|---|---|---|
| 48 | Search: Luganda word for porridge, obuugi | Nothing confirms "obuugi". Kept "porridge" in English and listed it under Open items. |
| 49 | Search: Uganda civil servant salary date | Found AllAfrica (Dec 2025). |
| 50 | Opened AllAfrica (Dec 2025) | Public service salaries are due by the 28th (Standing Orders 2021). Used for the month end post. |
| 51 | Search: Kampala market fire / eviction / KCCA Dec 2026 | Only older items (Nakasero fire Dec 2025, Katwe Mar 2026, street vendor evictions Feb 2026). Nothing live. |
| 52 | Search: Uganda Cranes Feb 2027 / AFCON 2027 dates | Found Pulse Sports. |
| 53 | Opened Pulse Sports | AFCON 2027 runs 19 Jun to 18 Jul. No February sporting anchor found. |
| 54 | Opened Wikipedia: Ugandan cuisine | Posho or millet is cooked as porridge for breakfast. |
| 55 | Search: "obuugi" Luganda porridge | Not confirmed. |
| 56 | Search: Kampala hashtags | displaypurposes and flick pages for #kampala and #uganda. Not opened. Tag liveness was **not verified** beyond this. |
| 57 | Search: Ugandan breakfast pairings | Found chefspencil. |
| 58 | Opened chefspencil | Chapati goes with morning tea; the rolex is a roadside snack; mandazi is mentioned. Used for Post 3. |

## Assumptions

1. **Audience:** urban adults 22 to 40 in Kampala and Wakiso who cook breakfast at home (the skill's default). Stockists are a separate broadcast audience.
2. **Register:** "Kampala street smart" was read as plain, quick Ugandan English with one Luganda sentence placed after the English and never inside it. Luyaaye was not used, because the module says to use it lightly and only for young audiences, and the brief's audience is broader.
3. **Brand type:** FMCG mass market row.
4. **Posting days and times:** Monday, Wednesday and Friday at 6:00 AM, 12:30 PM or 5:30 PM (module times). The one exception is the Ramadan post at 7:20 PM, after iftar.
5. **Broadcasts:** Tuesday 8:00 AM. Week 3 moves to Wednesday 8:00 AM because Tuesday 16 is the quiet day.
6. **Quiet day:** left fully silent rather than a plain line, because it is a 50th anniversary remembrance of a killing and a porridge brand has no standing to comment.
7. **Valentine's Day:** Sunday 14 is not an anchor day, so Friday 12 carries it.
8. **Ramadan:** Muslims are treated as a minority in Kampala (per the module), so the month keeps its rhythm and gets one post for the moment. Post 4 is worded to work whether Ramadan starts on the 8th or the 9th.
9. **Kitchen scenes:** set outside every neighbourhood named in the water reports: Ntinda, Mpererwe, Kibuli, Muyenga, Namasuba and Bwaise. Namasuba sits in Makindye Ssabagabo, which is not the "Makindye" in the reports, but it is close, so this is flagged here.
10. **Cooking fuel:** every scene uses a gas ring, to stay away from the unverified charcoal subject.
11. **Brand colours, pack format and handle:** unknown. The palette is proposed, the pack is drawn as a blank pouch, and the handle is a placeholder.
12. **Month end value line:** two 500 g packs at UGX 7,000 against one 1 kg at UGX 6,500. This is arithmetic from the brief's prices, not an invented offer, but it is still listed for approval.
13. **Cooking method (cold water paste):** written as general method, with no times or quantities, and flagged against the pack's own instructions.
14. **No nutrition, health or growth words anywhere:** checked by reading. Words like "energy", "strong" (except in "a strong first day") and "healthy" do not appear in captions.
15. **UGC repost:** no prize, because the brief gives none.

## Where SKILL.md was unclear or contradicted itself

1. **Pillar arithmetic with fractional targets.** At 12 posts the targets come out as 3.6, 4.2, 2.4 and 1.8 posts. The rules say to round P1 down, give spare slots to the pillar furthest under target, take the extra community load out of Lifestyle first, and keep Education at 2 or more. They do not say how to round the other three pillars, or in what order to apply the rules. The resulting 3/3/4/2 split here is defensible, but 3/2/4/3 also fits the words.
2. **The sensitive subjects rule cannot always be met, and the skill gives no fallback.** It asks for two reports from the last 60 days per subject, one of them from the last 14 days, "across the brief's cities". For power, no report from the last 14 days existed, and for charcoal none existed within 60 days. The skill only says what to do when a source will not open, not when no recent source exists. I treated both cases like a source that would not open. The skill also never says which subjects count as "touching" the product: is charcoal a "fuel" subject for a porridge flour? Floods and safety were not searched, and the rule does not say whether a subject can be skipped because it is out of season.
3. **The rule that a caption's place must match the picture clashes with saying where to buy.** "Any road, market or neighbourhood named in a caption matches the place in that post's own picture." Every product post naturally names the brief's markets (Nakasero, Owino, Kalerwe) as places to buy, but the picture is a home. I removed the market names from Posts 1 and 12 and kept them only in Post 8, whose video shows all three. The rule needs an exception for where to buy lines, or it quietly strips a brief requirement from most posts.
4. **When a gloss is needed for mixed language copy.** The rule says to gloss each caption "where the two differ", meaning the market language and the client's working language. For Uganda both are English plus a Luganda line, so it is unclear whether a whole caption needs a gloss or only the Luganda sentence. I glossed only the Luganda lines.
5. **Mixing languages mid sentence against the module's word list.** Step 6 says never mix languages mid sentence. The module offers "jjajja" as a word that "carries a caption", which is most natural inside an English sentence. These pull in opposite directions. I kept Luganda words out of English sentences, so Post 6 says "your grandmother".
6. **Hashtag categories are not defined.** Is #KampalaEats a category tag or a market cultural tag? What about #MadeInUganda or #MonthEnd? The four part mix check depends on this. I fixed a classification in the master list and kept to it all month.
7. **The 0.3 s per word law does not say how to count numbers and symbols.** A price card like "500 g · UGX 3,500" is ambiguous: do the "·" and "=" count as words? My checker first counted them and flagged holds as too short. I settled on not counting symbols.
8. **Story frames on posts.** The skill does not say whether a story attached to a feed post needs its own CTA, or whether the 3 to 5 word limit covers sticker text. I applied the word limit to the main line only.
9. **No rule for a broadcast on a quiet day that is not an anchor day.** The skill says "still pause paid posts and broadcasts that day" but not whether the broadcast moves or is dropped. I moved it one day later.
10. **The motion brief's MOTION line offers a tempo "set by the chosen track" for trending audio, but BEATS require bar.beat timing.** That timing cannot be written until the track is chosen. I used original 120 BPM tracks everywhere to keep the grid valid.
11. **The deliverable spec says nothing about internal fields that make factual claims.** The theme and visual direction fields are in the client's language and are not posted, so it is unclear whether the "never invent" rule covers them. I fixed two unsourced claims in those fields anyway: "busiest breakfast of the year" and "salaries landed".
12. **The skill never says the deliverable should not name its own reference files.** My first overview draft cited the module path, so a client would have seen internal plumbing. I removed it.

## Counts

- Posts: 12 (P1 3, P2 3, P3 4, P4 2). Short videos with motion briefs: 5 (Posts 1, 2, 8, 11, 12). Carousels: 2. Single image feed posts: 5.
- Stockist broadcasts: 4, all under 80 words.
- Quiet day: 1 (Tue 16 Feb).
- Captions: 17, all within word and hashtag ranges per the build checks.
- Open items: 19.
