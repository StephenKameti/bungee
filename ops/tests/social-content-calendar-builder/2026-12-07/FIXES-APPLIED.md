# Social Content Calendar Builder: fixes applied after the blind runs, 7 Dec 2026

Score in `SCORE.md`. Result: Brief A (Cántaro, Mexico City and Guadalajara): No, by small edits. Brief B (Jjuuni, Kampala): No, by small edits. Both blockers (grade line against scene light; motion holds) came from the skill and are fixed below. All paths are under `products/skills/social-content-calendar-builder/skill/`.

| # | File | Change | Why |
|---|---|---|---|
| 1 | `SKILL.md` Step 1 input 6, QA | A post is one idea on one date, counted once across platforms; attached stories and broadcasts do not count; a joined part week adds a post per extra anchor day | Both runners asked |
| 2 | `SKILL.md` Step 2, QA | Three hard rules (Pillar 1 at most 30%, no pillar above 40%, one community post a week) beat the brand type table, which is a target | Table and weekly minimum could not both be met |
| 3 | `SKILL.md` Step 1 defaults, QA | Captions and on screen text in the market's language; other fields in the client's working language; one line gloss where they differ | A runner invented the gloss rule |
| 4 | `SKILL.md` Step 5 | Hashtag spelling rule (no stripped mark that makes another word, one spelling all month); feed count covers short videos on the feed; none on stories | Accent trap in Spanish; inconsistent tags |
| 5 | `SKILL.md` Step 5 messaging block, Step 4 | Trade broadcast register: respectful address, greeting that does not assume gender, one stock action, no delivery promise, not a post. Broadcast image is a crop of the post's asset or its own full prompt | "don [nombre]" in every A broadcast; no trade rule |
| 6 | `SKILL.md` Step 4 compact brief, QA; `references/motion-brief.md` | BUILD FIRST and CHECK BEFORE FINAL lines; holds from and to, meeting the readability law, never overlapping unless stacked; typed on and two language rules; BPM set by the track for trending audio; static sticker stories get a frame list instead | Overlaps in A, a short hold in B, missing closing lines in both |
| 7 | `SKILL.md` Step 7 item 1, Step 4 visual direction, QA | The feed look grade carries no light source or time of day; each prompt states its own scene light | Blocking in both runs |
| 8 | `SKILL.md` Step 4 | One full prompt per photographic carousel frame; type frames as a design spec | Both runners asked |
| 9 | `SKILL.md` Step 1 defaults | Unknown image stack: name the tool by type, list the stack under Open items | Both runners asked |
| 10 | `SKILL.md` market layer, Step 3 example, Reference Files; `references/markets/east-africa.md`; `references/markets/east-africa-calendar.md` | Uganda layer reused from the Campaign Strategy Builder module: Luganda use and everyday words (draft until native check), places and retail, time zone and sunset, school fee squeezes, fixed dates with tone (Janani Luwum Day a quiet day, 50th in 2027; Buganda dates; weekend holiday check), Ramadan in Kampala (Kibuli, Old Kampala, iftar, the Muslim Supreme Council), Uganda tags kept apart, and a Uganda month guide. New rule: a module is a starting layer; research the rest for any country it covers in outline or not at all | Uganda was one line of dates; Ramadan and month guide were Kenyan and coastal |
| 11 | `references/global-cultural-moments.md` | Lent and Ash Wednesday added to moveable dates (10 Feb in 2027) | B runner had to find it |
| 12 | `SKILL.md` Step 3 | A quiet day that is not an anchor day moves no slot; paid posts and broadcasts still pause | B runner asked |
| 13 | `SKILL.md` Step 3; `references/global-cultural-moments.md` Ramadan row | Faith month against the brief's theme: keep the theme, set tone and timing by the size of the fasting audience | B runner improvised a tie break |
| 14 | `SKILL.md` Step 3 | National sensitive dates apply market wide; a regional one only in its region, noted elsewhere with no price push | A runner invented a "watch day" |

Dates added to the module were checked live: Janani Luwum Day Tue 16 Feb 2027 and the rest of Uganda's 2027 holidays (officeholidays.com), Ramadan from about 8 Feb 2027 (UAE astronomers' forecast), Ash Wednesday 10 Feb 2027 (Easter 28 Mar). Nothing in README.md was wrong, so it is unchanged. No platform or third party brand names were added; new lines carry no dashes or compound hyphens (four touched lines had old compound hyphens, now removed).

Zips rebuilt with `python3 scripts/build_products.py`: all seven built, exit 0.
