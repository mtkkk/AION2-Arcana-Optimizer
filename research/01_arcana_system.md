# AION 2 Arcana system - research 01

Confidence tags: [C]=confirmed by 2+ sources, [S]=single source, [I]=inferred. All sources English third-party DB sites unless noted.
Metabot data = Global client build 0.0.4387.0, updated for 2026-12-16 patch (Season 2).

## 1. Basics
| Fact | Detail | Conf | Source |
|---|---|---|---|
| Slot types | Chalice, Parchment, Compass, Bell, Mirror (5) + Scales (6th) | [C] | metabot.gg/en/aion-2/arcana, mobalytics/aoeah/mtmmo snippets |
| Scales | 6th slot, Transcendence drop. NCSoft release 260223 mentions "Scales" + sets Frenzy/Pure Blood (likely KR date). Metabot (global) lists Scales with Punishment/Protection/Indomitability sets only (no Magic/Vigor) | [S]/conflicting | metabot, gamewith.ai/aion2/en/arcana/scales, aoeah.com/news/4978 |
| Grades | Common/Rare/Epic/Unique ("Legend" used as 3rd name in some gamewith text) | [C] | metabot, gamewith |
| Max enhance | Common +2, Rare +3, Epic +4, Unique +5 | [S] metabot | |
| Equip req | char level 45 | [S] | metabot guides/arcana-guide |
| Main stat | "Empyrean Lord" stat per slot (Chalice Time/Space, Parchment Life/Destiny, Compass Freedom/Death, Bell Justice/Destruction, Mirror Illusion/Wisdom), value 8/12/16/20 by grade | [S] | metabot guide |
| Obtain | Transcendence dungeons (Deus Research Base: Chalice/Compass/Bell; Shattered Arkanis: Chalice/Parchment/Mirror), battle pass, coin shop; extract dupes -> Mysterious Crystals; transmute to chosen slot/set | [S] | metabot guide |
| Enhance | EXP-bar with Training Arcana fodder, no failure | [S] | metabot guide |
| Sets (global list) | Magic Armor, Primal Vigor, Indomitable Dedication, Punishing Overture, Protected Soul. 2pc/4pc bonuses | [S] | metabot arcana page |

Set bonuses (metabot): Magic Armor 2pc restore 1,500 MP at MP<=20% (30s CD); 4pc +1,000 PvE Def at MP>=50%. Primal Vigor 2pc +60 PvE Atk (HP>=70%); 4pc +150. Indomitable Dedication 2pc +5% PvP dmg tolerance; 4pc +50% PvP tol 5s on CC, +1000 crit resist (2m30 CD). Punishing Overture 2pc +5% PvE dmg tol; 4pc +100 PvE Atk, +5% boss dmg (HP>=70%). Protected Soul 2pc +5% restoration; 4pc +10% status resist, 10,000 shield 5s at HP<=30% (2m CD).

## 2. Skills on cards
- Cards give **skill levels** ("core function of arcana is to provide skill levels"). [C]
- Options are **rolled** when the card is obtained (random, not fixed per card). Pool depends on **slot type**, not set/name. [S metabot guide]
- Number of skill options by grade: Common 1, Rare 2, Epic 3, Unique 4. Each option starts Lv1, +1 per growth, **cap Lv4**. Growth picks a random granted option. [S gamewith, KR probability data]
- Metabot guide table instead says skill levels = 1/2/3/4 by grade (Common..Unique). Conflict: gamewith (options count + growth) vs metabot (level by grade). UNRESOLVED - verify in game.
- Per-slot pools (same for every class): Chalice = all 22 class skills (+stigma excluded); Parchment = 6 active; Compass = 6 active (incl. Defiance); Bell = 5 passive; Mirror = 5 passive. Scales/Chalice on gamewith show the 22-option table too.
- Class-specific: the pool is the class's own 22 skills. Cards are shared item names; skills come from the class equipping them.
- Overall skill level: points cap 10; Daevanion up to +4; arcana + ring lines push toward 20; stigma up to 20-25 [S gameplay.tips/guides/aion-2-skills-guide-active-passive-and-stigma.html]. Stack cap not confirmed.

## 3. Rings
- Rings roll a skill option **only when soul-bound**; each class has a pool of **12 skills**, each 8.33%; shown max level **Lv1**. [S metabot.gg/en/aion-2/items/gartua-ring] Rings also have 4 random stats + manastone sockets.
- Not an arcana item. Does the ring pool = the 12 active skills (Parchment+Compass)? Likely [I], not verified.
- Skills guide says "Ring Stat Lines and Arcana" give skill levels. [S gameplay.tips]

## 4. Classes (Global English)
Gladiator, Templar, Assassin, Ranger, Sorcerer, Spiritmaster, Cleric, Chanter, plus Brawler (metabot ring page) = "Fighter" (gamewith). 9 listed. KR names (from my memory, NOT verified this session): Gladiator=검성, Templar=수호성, Assassin=살성, Ranger=궁성, Sorcerer=마도성, Spiritmaster=정령성, Cleric=치유성 (inven title confirms), Chanter=호법성.

## 5. Global vs KR/TW
- Gamewith probabilities are from NCSoft **Korean** disclosure (2026-09-30); Global/TW not published; some options labeled "Korea/Taiwan first". 
- Gamewith lists extra types Key, Hourglass, Dice, Lantern (probably KR/TW-only or newer; global has 5+Scales). [I]
- Frenzy/Pure Blood sets: KR 2026-02/03 (inven 6438/6625); not in metabot global list.
- Global launch: conflicting (one guide says Oct 5 2026); Season 2 on 2026-12-16 with Scales slot (aoeah, single).

## 6. Best sources for card -> skills per class
| URL | Content | Lang |
|---|---|---|
| https://metabot.gg/en/aion-2/arcana | **Best.** Full per-class skill pools per slot (Chalice/Parchment/Compass/Bell/Mirror) for Gladiator, Templar, Assassin, Ranger, Sorcerer(Chalice cut off in fetch), Spiritmaster, Cleric, Chanter; Brawler not seen (page 146k chars, read in 2 parts). Global build | EN |
| https://gamewith.ai/aion2/en/arcana/{scales,chalice,parchment,compass,bell,mirror} | 22-option table per class (9 incl. Fighter) with %; grade->option count; has Arcana Option Simulator link. KR odds | EN |
| https://metabot.gg/en/aion-2/guides/arcana-guide | Mechanics, enhance EXP, sources | EN |
| https://metabot.gg/en/aion-2/items/gartua-ring | Ring skill-pool mechanics (12/class); other rings at /items/<slug> | EN |
| https://mobalytics.gg/gamebase/guides/aion-2-arcana | 403 to fetch | EN |
| inven.co.kr/board/aion2/6438/6625, 6544/... | KR patch notes / community; not fetched | KO |
Not found: a table listing Brawler pools on metabot (still to check), ring 12-skill lists per class.
