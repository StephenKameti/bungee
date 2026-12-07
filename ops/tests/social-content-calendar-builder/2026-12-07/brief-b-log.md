# Test log: social-content-calendar-builder, brief B (Jjuuni, Uganda, February 2027)

Run date: 7 Dec 2026. Tester: subagent, blind to earlier results in ops/tests/. No product files edited.

## Deliverables
- `brief-b.md`: the full calendar as Step 7 asks (overview, week by week, 12 per post entries with all six components, motion briefs, 4 stockist broadcasts, quiet day, hashtag master list, image priority, open items, quality check).
- `brief-b.html`: the self contained HTML file Step 7 "Visual format" asks for: tabs (overview, weeks 1 to 4, hashtags, image priority, open items), per post cards, copy button on every caption, broadcast, visual prompt and motion brief, cultural moment flags in a distinct colour, quiet day as its own card. Checked in headless Chrome at 390 px in light and dark: scrollWidth 390 on every tab, no sideways scroll.
- Post count: 12 posts (3 a week), plus 4 stockist broadcasts, plus 1 quiet day card. 20 platform captions, 3 story texts, 15 visual prompts (12 post + 3 broadcast images; the week 1 broadcast also gets one), 13 motion briefs.

## References loaded
1. `SKILL.md` in full.
2. `references/markets/east-africa.md`: loaded because the market is Uganda and the module says it covers "Kenya, with notes for Uganda". Used: Uganda fixed dates line, Islamic calendar section, Languages by country (Uganda: English leads, Luganda for Kampala, native check), Uganda hashtags (#Kampala #KampalaEats #Uganda #MadeInUganda), monthly rhythm, weekly moments, posting times.
3. `references/markets/east-africa-calendar.md`: FEBRUARY section read (Kenyan only, see below).
4. `references/global-cultural-moments.md`: Feb 14, moveable faith dates (Ramadan, Lunar New Year, Easter/Lent).
5. `references/motion-brief.md`: compact brief format, craft laws, format presets, 120 BPM bar maths.
6. `references/markets/TEMPLATE.md`: read for completeness; not filled (no instruction to build a Uganda module during a calendar job).
7. README.md (to understand promises for scoring).

## Questions I would have asked (and the answer I took)
1. Market: stated (Kampala and Wakiso, Uganda). No question needed.
2. "3 posts a week": does the WhatsApp stockist broadcast count as one of the three? Took: no. 12 consumer posts plus one stockist broadcast a week attached to a post card.
3. Brand colours and pack design? None given. Took: proposed palette, marked proposed, listed in open items.
4. Are the prices recommended retail across market stalls and small shops? Took: yes, used as given, flagged.
5. Do you want "obusera" in captions, given Luganda speakers in Kampala usually use a different word for porridge and bushera/obusera reads as a western Uganda sorghum drink term? Took: brief's word, flagged.
6. May children appear on screen, given the no child growth or nutrition mandate? Took: one child in one image, no claims, flagged.
7. Do you have an offer for month end? None given. Took: no discount, stock up framing only.
8. Which image tools does your team use? Took: tool type only.
9. Stockist ordering process, rep name, delivery terms? Placeholders.
10. Silence on Janani Luwum Day (50th anniversary) acceptable? Took: yes, silent.

## Research and sources
- Uganda 2027 public holidays (Tue 16 Feb Archbishop Janani Luwum Day is the only February holiday; Eid al Fitr Tue 9 Mar; Women's Day Mon 8 Mar): https://www.officeholidays.com/countries/uganda/2027
- 2026 was the 49th Janani Luwum commemoration, so 2027 is the 50th: https://allafrica.com/stories/202602170604.html and https://nilepost.co.ug/news/320445/kaziimba-urges-national-unity-as-uganda-marks-49-years-since-luwums-martyrdom?amp=1
- Ramadan 2027 expected to start about 8 Feb, Eid about 9 or 10 Mar, moon sighting: https://www.thenationalnews.com/news/uae/2026/10/06/ramadan-2027-uae-dates-eid-al-fitr-holiday/ (matches the module's "about 8 February").
- Porridge and bananas used to break the fast in Uganda: https://www.muscatdaily.com/2022/04/18/fervour-of-ramadan-inescapable-in-uganda ; "iftar" is the term in Ugandan media (KCCA): https://kcca.go.ug/news/686 ; an Al Jazeera headline indicates "daku" (pre dawn meal) is also used by Ugandan Muslims: https://www.aljazeera.net/politics/2025/3/10/ (headline only, not read).
- Ash Wednesday 10 Feb 2027: https://www.calendardate.com/ash_wednesday_2027.htm
- School calendar: Ministry 2026 calendar lists Term I 2 Feb to 1 May 2026 and third term holidays to 31 Jan 2027, so Term I 2027 likely opens about 1 Feb (unconfirmed): https://www.pulse.ug/story/ministry-releases-2026-school-calendar-outlines-term-dates-and-national-activities-2026010609075239130 ; 2026 reopening was delayed to 10 Feb: https://nilepost.co.ug/academic%20calendar/314618/govt-delays-reopening-of-schools-to-february-10 . An international school calendar (one school only, not used): https://www.isu.ac.ug/...School Calendar 2026-2027.
- Kampala sunrise about 6:55 AM, sunset about 7:11 PM in February: https://sunrisesunset.io/ug/central-region/kampala/
- Local porridge naming: could not verify the Luganda word. Wikipedia Ugandan cuisine fetch was blocked (permission not answered); https://akitcheninuganda.com/page/44/ names only "bushera".
- Not researched, from general knowledge and flagged: Kampala neighbourhoods (Kibuli, Old Kampala, Ntinda, Najjera, Kira), Jinja Road traffic, gomesi and kanzu, sigiri stove, lemon in millet porridge, akogo thumb piano, Luganda greetings.

## Where the skill was unclear, contradictory, Kenya specific or left me improvising

### The three biggest
1. **No Uganda calendar layer; the month file is Kenya only.** `east-africa-calendar.md` FEBRUARY is purely Kenyan (rugby sevens, "Mpendwa" Swahili Valentine's, Kenyan half term). For Uganda the module gives one line of fixed dates and nothing for Uganda's monthly rhythm, school terms, sport, sensitive dates, or Ramadan practice. It lists "FEB 16 Janani Luwum Day" with no guidance on whether it is promotional, reflective or quiet, while it explicitly marks Liberation Day "keep brands out" and Martyrs' Day "reverent". I had to research it and decide it is a quiet day (50th anniversary). The Ramadan section uses Swahili coastal terms (futari, daku) and coastal cities only; Kampala's Muslim neighbourhoods and Ugandan usage ("iftar") are absent.
2. **Pillar maths contradict each other at 3 posts a week.** FMCG table says Community 20% (2.4 of 12 posts), but "Required minimum: 1 community post per week" forces 4 of 12 (33%). Brand Pillar says "maximum 30%" in the pillar text while the quality check says "No more than 30%" and Step 2 says "no more than 40% in any pillar". With 12 posts the FMCG split cannot be hit; I took P1 3, P2 3, P3 4, P4 2 and explained it. The skill should say which rule wins.
3. **The theme collides with Ramadan and the skill gives no tie break.** The global file says Ramadan "shapes the whole month where Muslims are many: post food near the evening meal ... shift posting times". The brief's theme is "Morning made at home" and most posts are 6:00 AM food content. Kampala is mixed (not the coast), and the skill gives no threshold for "where Muslims are many". I kept morning posts for the majority, added one sunset Ramadan post, and kept no food content mocking the fast. Improvised.

### Other issues
4. **Language rule vs brand tone.** "Never mix languages mid sentence unless the brand is explicitly built on a code switch register." The brief says "Kampala street smart", which in practice is English with Luganda dropped in. Not clear whether that counts as a code switch brand. I kept Luganda as standalone sentences (Kale. Webale nnyo.). The Uganda language note says "write the local line in Luganda" but gives no Luganda openers, unlike the Swahili ones ("Saa hii...") in SKILL.md and the module.
5. **Swahili listed as a word count example** in Step 5 but nothing on Luganda, which is the language actually needed here.
6. **Messaging broadcast spec assumes consumers.** Step 5 messaging rules ("Reply to order", "Hey, just wanted to let you know") fit consumers; the brief's broadcast is B2B to stockists. No guidance on a trade audience, cadence, or whether broadcasts count toward posting frequency. Also "image attached separately" with no rule for whether that image needs its own full prompt; I wrote one each.
7. **Kenyan examples inside SKILL.md core text**: Step 3 header "Example: East Africa (Kenya)", Step 6 Kenya register (Sheng) and Swahili openers. Fine as examples, but they are the only worked case and lean the writer toward Kenya. The module's hashtag sets are mostly Kenyan; Uganda gets four tags, and there are no Uganda food, category or short video tags.
8. **Optimal posting times** are "Nairobi" (6:00, 12:30, 5:30). Same time zone, so usable, but not stated as valid for Kampala. Ramadan time shifts are not given for Kampala (I used sunset 7:11 PM from research).
9. **Monthly rhythm says "Nairobi anchored, broadly true across urban East Africa"**: no Uganda pay date facts. I assumed month end pay in the last week.
10. **Carousels and stories**: Step 4 asks for one visual direction per post, but a 5 slide carousel needs more; no rule on whether every slide needs a standalone prompt. I wrote a full prompt for slide 1 and specified type only slides in words. Stories: "every short video, story or animated post" carries a motion brief, which makes a single static poll frame need a full motion brief; I wrote them, but it is heavy.
11. **Motion brief closing lines**: `motion-brief.md` says "Close every motion brief with Build first and Check before final", but the compact format in SKILL.md does not include them. I followed the compact format; unclear which applies.
12. **"The tool" in visual direction** assumes knowledge of the user's image stack, which the brief never gives.
13. **Quiet day rule** says to move the anchor slot "to the nearest suitable day"; it does not say what to do when the quiet day is not an anchor day (here Tue 16). I recorded "no slot moves".
14. **Ash Wednesday / Lent** is not in the global moveable list (only Easter and Good Friday), yet it matters for a food brand in a majority Christian market. Had to find it myself.
15. **Mandatory claims guidance**: the skill has no guidance on restricted categories (food for children, health adjacent claims). "Especially important for FMCG and health brands" pushes Education content, which here had to stay purely practical (method, storage) to avoid nutrition claims.
16. **Hashtag liveness** ("check that a tag is live") cannot be done from research tools; listed as an open item.
17. **One specific local reference per week "sourced from the market module or research, never invented"**: the module gives no Kampala neighbourhoods or places at all, so every place except the three markets in the brief came from general knowledge (flagged in open items as needing a local check).
18. **Step 7 single post guidance** asks for 2 caption variants (business language and local language led) "where platform allows", but the full calendar spec does not; I did not write Luganda led variants for the month. Unclear if the full calendar should have them.

## Items for the main session (not memory)
- No memory was read or used in this run.
