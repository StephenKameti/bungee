# Social Content Calendar Builder: proof run scored 17 Dec 2026

**Brief A (Cántaro, Mexico): No, by one edit. Brief B (Jjuuni, Uganda): Yes.**

Yes means I would send it to the client unchanged. Both calendars read in full in Markdown; counts run by script; both HTML files opened in headless Chromium. This run is the proof run for the eight fixes that went into `SKILL.md` on 14 Dec (section 4 of the 14 Dec `SCORE.md`).

## 1. The eight fixes

| # | Fix (14 Dec) | Result | Evidence |
|---|---|---|---|
| 1 | Official calendars (Step 3) | Proved | B searched the ministry site and five national outlets (log lines 28 to 43) and found Term I on Mon 1 Feb, S1 on 15 Feb, S5 on 22 Feb (lines 27 to 34). Post 1 is now the first school morning (line 86), Post 7 is S1 reporting day (line 501), broadcasts 1 and 3 follow the term (lines 172, 632), the missing circular is an Open item (line 910). A used SEP's own page plus Récord and Expansión (log lines 51 to 55, 82): return Thu 7 Jan, CTE Fri 29 Jan, rest day Mon 1 Feb, all used (lines 21, 241, 740) |
| 2 | Sensitive subjects: two reports per subject, one within 14 days, one search for an end or relief date | **Partly** | Followed to the letter in both: A water has four reports, two within 14 days, and an end date search (log lines 84, S6); B water and prices pass, power is held back and asked as Open item 17 because no 14 day report exists (lines 58, 915). But the end date search in A found an October story ("first stage to March 2027") and missed the governor's 14 Dec announcement that the rotation is being removed, with 90% of colonias already on daily supply (section 3). So the calendar states a rotation the state says is ending (lines 25, 29, 31, 460). Neither runner searched every subject: A skipped power, fuel, floods and safety (log line 86); B skipped floods and safety (log lines 91, 92) |
| 3 | Never send people to the pack for an unconfirmed fact | Proved | No caption in either calendar points to the pack, label or site (grep: 0 hits). A shows the refill with no measures and asks for the method (lines 514, 575, 830). B writes the cold paste method as general practice with no time or quantity and asks whether it matches the pack (lines 190 to 217, 902) |
| 4 | Open items as questions; list every carrier of a line that may be pulled | Proved | A's 15 items (lines 827 to 841) and B's 19 (lines 899 to 917) are all questions to the client. A item 2 lists 23 carriers of the campaign line; grep finds the line on every caption plus text on screen at lines 115, 293, 570 and broadcast line 194, all listed. B item 6 lists every place the price comparison runs |
| 5 | Hashtag four part mix counted on every feed caption | Proved | Script: 13 of 13 feed captions in A and 12 of 12 in B carry brand 1, campaign 1 to 2, category 3 to 4, market cultural 3 to 5. B prints the mix under each caption |
| 6 | Pillars counted in posts; Community excess out of Lifestyle; Education at least 2 | Proved | A 3/4/4/2 of 13 (line 17); B 3/3/4/2 of 12 (lines 16 to 23). B's Education is 2 for the first time in three runs. Both runners say the order of the four rules is unclear (A log line 111, B log line 129); see fix 3 below |
| 7 | Campaign line in another language: two local rewrites | Proved | A line 827 offers "Menos plástico, igual de limpio." and "Este año, menos plástico. Lo limpio, igualito." The first is natural Spanish and runs all month. Not exercised in B (line and copy both English) |
| 8 | A place named in a caption matches the picture | Proved, with a side effect | A: Portales (lines 370, 384, 650, 663), Santa Tere (473, 487). B: Gayaza Road and Mpererwe (649, 664), Namasuba and Entebbe Road (695, 714), the three markets in the Post 8 film (560, 592). Side effect: to obey the rule B stripped the brief's markets from the where to buy lines of Posts 1 and 12 (lines 114, 833; log line 131) |

Six proved, one proved with a side effect, one partly. Fix 2 is the third run in a row where the Guadalajara water status is behind the news.

**Script checks.**

| Check | A | B | Rule |
|---|---|---|---|
| Short video captions | 6 captions, 30 to 48 words, 5 or 6 tags | 5 captions, 39 to 52 words, 5 or 6 tags | 30 to 80, 4 to 6 tags |
| Feed captions (video posts, stills, carousels) | 13 captions, 42 to 77 words, 9 to 11 tags | 12 captions, 45 to 82 words, 9 to 11 tags | 40 to 120 (30 to 80 on video posts), 8 to 12 tags |
| Four part hashtag mix | 13 of 13 | 12 of 12 | every feed caption |
| Broadcasts | 4, 62 to 71 words, no tags | 4, 51 to 62 words, no tags | 80 max |
| Hyphens, en dashes, em dashes in copy | 0 | 0 (one hyphen in the programme name "K FLOWS" in the overview, line 50) | 0 |
| Third party brand or platform names in copy | 0 (the holding reply names SIAPA, a public utility) | 0 | 0 |
| Dates against 2027 weekdays | 120 checked, 0 wrong | 86 checked, 0 wrong | all |
| Posts per week | 4, 3, 3, 3 (13; Fri 1 Jan joined to week 1) | 3, 3, 3, 3 (12) | 3 a week plus joined anchor days |
| Motion briefs | 6 of 6 short videos, each with Build first and Check before final | 5 of 5 | every short video |

**HTML (Step 7), headless Chromium, 390 px and 1280 px, light and dark.**

| Check | A | B |
|---|---|---|
| Renders, no script errors | Yes | Yes |
| Tabs (overview, 4 weeks, hashtags, image priority, open items) | 8 tabs, each click swaps the panel | 8 tabs, each click swaps the panel |
| Copy buttons | 53 (48 copy blocks in the Markdown); a click puts the caption on the clipboard | 50 (43 copy blocks); a click works |
| Sideways scroll at 390 px | None on any tab in either scheme (page width 390); the tab strip scrolls inside itself | Same |
| Dark mode | Yes (body turns #141C1F) | Yes (body turns #17110E) |
| Moment flags in their own colour; quiet day as its own card | 9 flagged cards; a "None this month" quiet card | 16 flags; the Luwum Day quiet card |

## 2. Verdicts

### Brief A: No, by one edit

Blocking:
1. **The Guadalajara water note is behind the news, and the holding reply says something the state says is ending.** Line 25 says the rotation runs "to March 2027 with no exact end day"; line 31 repeats it; the Week 3 context (line 460) says "Water rotation continues in 627 Guadalajara colonias" for 18 Jan; and the holding reply (line 29), the one line meant to be posted, opens "Sabemos que en muchas colonias de Guadalajara el agua llega por rotación". On 14 Dec, three days before this calendar, Governor Lemus announced the progressive reduction of the rotation "hasta su total eliminación", with 90% of the Miravalle colonias already on daily supply and normal service expected "en los próximos días" (Crónica and Excélsior, 14 Dec). The 4 Dec announcement from the last review is missing too. A Guadalajara client reads this in the first minute. Fix: rewrite line 25 as dated fact ("since 14 Dec the state is removing the rotation in stages, no end date; users may still see cuts"), cut "continues" from line 460, and make the holding reply true either way: "Sabemos que en Guadalajara el agua ha cambiado la rutina de muchas casas. Sigue los avisos oficiales de SIAPA para tu colonia. Si tienes dudas sobre tu recarga, escríbenos por mensaje directo y te respondemos personalmente." Keep every Guadalajara scene free of tap water; that care still stands.

Not blocking:
1. Open item 3 (line 829) asks about colonias "on SIAPA's rotation for water quality"; update its wording with the blocker.
2. Power, fuel, floods and safety were never searched (log line 86).
3. Post 13 (line 760) "Cuatro días con todos en casa": Fri 29 is a school day off, not a work rest day, so most adults are at work. "Viernes sin clases" in the first line is right; "todos en casa" overstates it.

The rest is the best Cántaro yet. "En la Portales, lo de vidrio no se tira" (line 370), "Sabe quién se mudó, quién se va de puente y a quién se le acabó el jabón" (line 651) and the rosca to Candelaria thread (Posts 3 and 12) are work I would sign. Every SEP, wage and league date is right, the campaign line now reads as Spanish, and the claims register is airtight.

### Brief B: Yes

Last run's blocker is gone: the month opens on the first school morning, S1 and S5 days carry posts and broadcasts, and the Luwum Day quiet day is handled with care. "Term One. Day one. Uniforms ironed, shoes found, taxi fare counted." (line 93), "The suitcase is packed. The name is on everything. The new shoes still pinch." (line 508) and the month end maths (line 816) are copy I would send. Prices, dates and the Ramadan timing all check out. I would send it.

Not blocking, fix on the next pass:
1. Light against the clock. Kampala's sunrise in February is about 7:00 and civil dawn about 6:38, yet Posts 10 (6:05), 1 (6:10, "just before sunrise"), 7 (6:15) and 9 (6:30, "turning gold low on the horizon") describe dawn light (lines 131, 529, 664, 714). At those times it is dark outside. Move the clock to 6:45 or write lamp light and a dark window.
2. Post 7 (line 514) says "Kale, genda bulungi" to every S1: that is the singular. To many it is "Mugende bulungi". It is in the native check list (line 906), but it is the same number agreement slip as the 10 Dec Webale error.
3. Luganda mid sentence: "Mwebale nnyo to all of them." (line 464), "Gyebale ko to every trader up before us." (562), "Gyebale ko to every one of them." (577). Step 6 says never mix mid sentence, and the log (line 133) says this was avoided.
4. Kibuli (Post 4) and Muyenga (Posts 5 and 7) sit in Makindye Division, and "Makindye" is one of the water areas the overview says scenes avoid (lines 50, 52). Confirm the report means the hill, or move those kitchens.
5. Line 36: the AFCON final is Sat 17 Jul 2027 per CAF, not 18 Jul.
6. Line 45 and Open item 11 say the 2026 UCE results "may land this month". S5 placement on 11 to 12 Feb cannot happen before them, so they land by early February at the latest. Say so.
7. Wed 17 Feb lists Post 8 (12:30 PM) before broadcast 3 (8:00 AM) (lines 547, 626). Strict order should run by time on a shared day.
8. Broadcast 2 (line 377) calls Tue 9 Feb "mid month".
9. Four prompts start a sentence with a lower case "a plain stand up pouch" (lines 248, 357, 529, 714). Small, but it is pasted as is.
10. Floods and safety were not searched (log lines 91, 92).

## 3. Facts checked

| Fact | Result | Source |
|---|---|---|
| Guadalajara rotation runs to March 2027 and "continues" in January (A lines 25, 31, 460, holding reply 29) | **False now.** On 14 Dec the governor announced the progressive reduction of the rotation until it is removed, 90% of the Miravalle colonias on daily supply, normal service expected in the coming days; no end date. The 4 Dec Uno TV report had already announced a wind down from 15 Dec | [Crónica, 14 Dec, opened](https://www.cronica.com.mx/jalisco/bienestar/2026/12/14/anuncia-lemus-eliminacion-gradual-de-tandeos-y-normalizacion-del-agua-en-el-amg/), [Excélsior, 14 Dec, opened](https://www.excelsior.com.mx/nacional/jalisco-inicia-eliminacion-tandeos-agua-area-metropolitana-guadalajara), [Uno TV, 4 Dec](https://www.unotv.com/estados/jalisco/jalisco-eliminara-gradualmente-los-tandeos-de-agua-en-guadalajara-a-partir-del-15-de-diciembre/) |
| SEP: break 21 Dec to 5 Jan, Wed 6 Jan suspended, classes back Thu 7 Jan, CTE Fri 29 Jan (A lines 21, 57, 639) | True | [El Imparcial, 5 Dec, opened](https://www.elimparcial.com/mexico/2026/12/05/vacaciones-de-diciembre-2026-sep-confirma-19-dias-de-descanso-para-educacion-basica-en-mexico/), [El Cronista, 3 Aug, opened](https://www.cronista.com/mexico/actualidad-mx/oficial-y-confirmado-mario-delgado-cambio-el-calendario-de-la-sep-y-adelantara-el-regreso-a-clases-se-acortan-las-vacaciones-de-invierno/) |
| Mon 1 Feb federal rest day, so a four day break 29 Jan to 1 Feb (A line 21) | True, from the 14 Dec check | [Plano Informativo, 27 Nov](https://planoinformativo.com/1184646/el-primer-megapuente-de-2027-sep-une-descansos-de-enero-y-febrero-en-estas-fechas) |
| Minimum wage up 10.5% from 1 Jan 2027 (A lines 21, 57) | True. MXN 348.12 a day from 315.04; 5% in the northern border zone | [Expansión, 7 Dec, opened](https://politica.expansion.mx/mexico/2026/12/07/salario-minimo-2027-aumenta-10-5) |
| League football returns Fri 8 to Sun 10 Jan (A lines 21, 241) | True. Clausura 2027 matchday 1, 8 to 10 Jan | [Uno TV, 13 Dec, opened](https://www.unotv.com/deportes/clausura-2027-cuando-inicia-y-cuales-son-las-fechas-importantes-calendario-de-partidos-y-clasicos/) |
| Tlahuelilpan mourning day 18 Jan (A line 23) | Matches the public record (explosion 18 Jan 2019); runner opened Excélsior, I did not reopen it | Runner log F26 |
| Uganda Term I 1 Feb to 30 Apr; S1 placement 28 to 29 Jan, reports 15 Feb; S5 placement 11 to 12 Feb, reports 22 Feb (B lines 27 to 34) | True, every date | [Pulse Uganda, 1 Dec, opened](https://www.pulse.ug/story/uganda-2027-school-calendar-released-february-1-2026120104133647946), also [Nile Post](https://nilepost.co.ug/education-2/392055/schools-to-reopen-on-february-1), [Monitor](https://www.monitor.co.ug/uganda/news/national/education-ministry-releases-2027-school-calendar-warns-against-holiday-teaching-5690662) |
| Luwum Day Tue 16 Feb 2027, 50th anniversary (B line 33) | True. Killed 16 Feb 1977 | [Office Holidays, opened](https://www.officeholidays.com/countries/uganda/2027) |
| Ramadan expected Mon 8 Feb (B line 28) | True as a forecast; sighting decides | [Daily Pakistan, 10 Dec, opened](https://en.dailypakistan.com.pk/10-Dec-2026/ramadan-2027-expected-to-start-on-february-8-check-eidul-fitr-dates), [Gulf News](https://gulfnews.com/uae/ramadan/when-does-ramadan-2027-begin-everything-you-need-to-know-1.500630523) |
| Eid al Fitr expected Tue 9 Mar (B line 36) | Partly. Office Holidays says 9 Mar; UAE based forecasts say 10 Mar. Outside the month, so not blocking | Same two sources |
| Iftar about 7:07 PM, suhoor ends about 5:50 AM in Kampala (B line 28) | True. Computed: sunset 19:05 to 19:07, 18 degree dawn 05:47 to 05:50 through February | NOAA solar formula, 0.35 N 32.58 E, UTC+3 |
| Dawn light at 6:05 to 6:30 in prompts (B lines 131, 529, 664, 714) | **Wrong.** Sunrise about 07:00, civil dawn 06:38 | Same computation |
| Ash Wednesday 10 Feb (B line 29) | True. Easter 2027 is 28 Mar | Computed |
| 2025 UCE results out Fri 13 Feb 2026 (B line 45) | True | [Pulse Uganda, 12 Feb 2026](https://www.pulse.ug/story/date-for-release-of-2025-uce-results-announced-2026021201274509092), [AllAfrica](https://allafrica.com/stories/202602120435.html) |
| AFCON 2027 19 Jun to 18 Jul (B line 36) | Partly. Opening Sat 19 Jun, final Sat 17 Jul | [CAF, opened](https://www.cafonline.com/afcon2025/news/road-to-east-africa-caf-announces-kick-off-final-and-qualifiers-dates-for-the-totalenergies-caf-africa-cup-of-nations-pamoja-2027/) |
| Inflation 7.2% in Nov, maize flour up 12.5% (B line 54) | True, from the 14 Dec check; the figures match | [Rio Times, 30 Nov](https://www.riotimesonline.com/uganda-inflation-november-2026/) |
| Kampala water areas and K FLOWS timeline (B line 50); EPRC 8.8% for low income households (B line 54) | Not verified. I could not find the Nile Post 6 Nov, UBC 7 Dec or EPRC 16 Dec pages; the AllAfrica 3 Nov NWSC story I opened names other areas and puts the network project at Aug 2027 | [AllAfrica, 3 Nov, opened](https://allafrica.com/stories/202611040421.html) |
| Mpererwe on Gayaza Road, Namasuba on Entebbe Road (B Posts 9, 10) | True | Geography |

Not checked: the Santa Tere market street and the calle Rumania glass tianguis (A Posts 6, 8; the runner cites 2022 and 2024 guides), the Cutzamala levels (A line 27), the Uganda power reports (B line 58).

## 4. Skill fixes, in priority order

1. **`SKILL.md` Step 3, Sensitive subjects.** *Caused A's blocker, for the third run running.* After "search once for any announced end, change or relief date." add:
   "Run that search last, with the subject, the city and the current month and year in the query, and open the three newest results. Report the newest official statement, not the first end date you find. Write every live fact with its date ('as of 14 Dec'), never as true for the target month. Write the holding reply so it stays true if the problem ends or grows before the post date: no rota, no end date, no number in it. When the problem touches how the product is used (a cleaner mixed with tap water where tap water is the problem), keep that use out of scenes set in the affected city and ask about the claim under Open items."

2. **`SKILL.md` Step 3, Sensitive subjects.** *Caused the skipped subjects in both runs and the runners' "no fallback" question (B log line 130, A log line 118).* Replace "Check each city in the brief for a live problem" with "Search each of the six subjects for each city in the brief", and add after "do not state it as fact.":
   "When no report from the last 14 days exists, treat the point like a source that will not open: keep it out of the copy, keep the scenes clear of it and ask about it under Open items. A subject may be skipped only with a one line reason in the overview, such as the dry season for floods."

3. **`SKILL.md` Step 2**, hard rules paragraph. *Answers both runners' rounding question (A log line 111, B log line 129).* Replace from "When they clash, the hard rules win:" to "which is correct." with:
   "Work in whole posts, in this order. 1. One Community post a week. 2. Pillar 1 is its target share times the post count, rounded down, and never above 30%. 3. In a month of 12 or more posts, Education gets at least 2. 4. Give each post left, one at a time, to the pillar furthest under its target in posts; on a tie, Lifestyle first. 5. Check no pillar is above 40%. At 3 posts a week Community lands near 33%, which is correct."
   (Run on this month's counts it gives A 3/4/4/2 and B 3/3/4/2, the splits both runners chose, with no second reading.)

4. **`SKILL.md` Step 6, Always**, the place bullet. *Caused B to strip the brief's markets from Posts 1 and 12 (B log line 131).* Add to the end of the bullet:
   "A line that says where to buy (a market, a shop type or a stockist the brief names) is exempt: it may name places the picture does not show."

5. **`SKILL.md` Step 4, Visual direction.** *Caused the dark dawns in B Posts 1, 7, 9 and 10.* Add after "Never 'as post 3' or 'same scene'.":
   "When a prompt names a clock time, its light matches the real sun in that city on that date. Look up sunrise and sunset once for the month and put them in the overview."

6. **`SKILL.md` Step 6, Local language caption rules.** *Caused B line 514 and lines 464, 562, 577.* Add:
   "- A local line addressed to many people takes the plural form; addressed to one, the singular. Check every greeting, thanks and farewell for who it speaks to.
   - A local greeting or thanks is its own sentence. Never run English on after it in the same sentence: 'Gyebale ko to every trader' becomes 'Gyebale ko. This one is for every trader up before us.'"

7. **`SKILL.md` Step 3, Official calendars.** *Caused B line 45 and Open item 11.* Add at the end:
   "When a placement or reporting date in the month depends on exam results, the results come before it: date them as before that day, not as maybe this month."

8. **`SKILL.md` Step 7, item 2.** *Caused B's Wed 17 order (lines 547, 626) and the runner's question on a broadcast that meets a quiet day (B log line 137).* Replace "posts, broadcasts and quiet days in strict date order" with:
   "posts, broadcasts and quiet days in strict date and time order, the earlier send first on a shared day. A broadcast that falls on a quiet day moves to the next working day"

9. **`SKILL.md` Step 5, Photo and stories feed, Hashtag count.** *Answers A log line 117 and B log line 134.* Add after "counts as market cultural.":
   "A city, neighbourhood or national pride tag counts as market cultural; a food, dish or method tag counts as category. Use one classification all month and print the mix under each caption."

On the runners' other "unclear" points: story sticker text (A log 116, B log 136) and the tempo for trending audio (B log 138) are worth a line in `references/motion-brief.md` but did not cause an error. B's own catch that the overview first cited the module path (log line 140) is worth one sentence in Step 7: "Never name the skill's own files or modules in the deliverable."
