# AION 2 Knowledge Base

Shared knowledge for future sessions. **The user plays the GLOBAL version.** KR/TW have more content and different numbers. Prefer Global names and sources, and flag anything that comes only from KR/TW.

Last research: 2026-12-17, the day after the Season 2 patch of 2026-12-16 (Global client build 0.0.4387).
Confidence tags: **[C]** = confirmed by 2+ sources, **[S]** = single source, **[I]** = inferred, **[?]** = unknown or conflicting, **[U]** = confirmed in game by the user and their friends (wins over any website).

## 0. Confirmed in game by the user (Global) [U]
- The simulator only considers **Unique** cards, always enhanced to **+5**.
- A card can have at most **+4 on any one skill**.
- **Scales is live on Global.** Its max enhance is +5. Scales only comes in the **Indomitable Dedication, Punishing Overture and Protected Soul** sets; there is no Primal Vigor or Magic Armor Scales.
- **Every ring can roll skill lines, but only active skills.**
  - A regular Unique ring has 4 lines, plus 1 from a Philosopher's Stone, for 5 in total.
  - A crafted ring has 5 lines, plus 1 from a Philosopher's Stone, for 6 in total.
- **Transmuting a new card (Global):**
  - You can choose which skills the card gets.
  - Choosing all 4 skills costs **11M kinah + 70 Soul Crystals**, and the crystals take a long time to gather.
  - **Magic Armor and Primal Vigor** cards only let you choose **2 skills**; the other 2 are random.
  - The cost of choosing fewer skills is unknown.
- **Level reroll:** redistributes a card's levels at random. Each try costs **100k kinah + 2 Soul Crystals**.
- Compass cards without Defiance exist. Defiance is one of the 6 skills a Compass card can roll, not a guaranteed one.

Raw research and machine-readable data are in `research/`:
- `arcana_skills.json`: the 22 arcana skills of each class, tagged by slot, with KR draw rates.
- `rings.json`: the 12-skill ring pool per class, ring items and rules.
- `01_arcana_system.md`, `02_class_skill_pools.md`, `03_rings_and_rules.md`: the agents' detailed notes, with source URLs.

---

## 1. Classes (9 on Global)
Gladiator (검성), Templar (수호성), Assassin (살성), Ranger (궁성), Sorcerer (마도성), Spiritmaster (정령성), Cleric (치유성), Chanter (호법성), Brawler (gamewith calls it "Fighter").
- KR names come from memory and are not verified [I]. Brawler's KR name is unknown.

## 2. Arcana: what it is
- Cards whose main job is to give **+skill levels** to your own class's skills [C]. Cards are shared items; the skills on a card come from the class that holds it.
- You can equip from character level 45 [S].
- **Slots on Global: Chalice, Parchment, Compass, Bell, Mirror, plus Scales** (added in Season 2) = **6 cards** [C/S].
  - KR/TW also have Key, Hourglass, Dice and Lantern. **These are not on Global** [S].
- Each slot also gives one "Empyrean Lord" main stat. Its value is 8/12/16/20 by grade [S].

| Slot | Main stat | Skill pool (per class) |
|---|---|---|
| Chalice | Time / Space | all 22 skills |
| Scales | ? | all 22 (gamewith only, Global pool not verified) [S] |
| Parchment | Life / Destiny | 6 active skills |
| Compass | Freedom / Death | 6 active skills (Defiance is one of them, but a card doesn't always have it) |
| Bell | Justice / Destruction | 5 passive skills |
| Mirror | Illusion / Wisdom | 5 passive skills |

Parchment, Compass, Bell and Mirror split a class's 22 skills between them with no overlap (6+6+5+5). Chalice and Scales can roll any of them [C].

### Grades, options and enhancement
| Grade | Skill options | Max enhance | Skill levels when maxed |
|---|---|---|---|
| Common | 1 | +2 | 1 + 2 = 3 |
| Rare | 2 | +3 | 2 + 3 = 5 |
| Epic | 3 | +4 | 3 + 4 = 7 |
| Unique | 4 | +5 | 4 + 5 = 9 |

- How the levels work:
  - Each option starts at **Lv1**.
  - Each enhance adds **+1 to a random option** already on the card.
  - Each option **caps at Lv4**.
  - This is moderate confidence [C]: gamewith and gameplay.tips agree, but metabot says "level 1/2/3/4 by grade", which probably means the option count.
- How the options are rolled:
  - Options are rolled when the card drops. They are random and do not depend on the card's name or set.
  - The pool depends only on the slot [S].
  - The same skill can't appear twice on one card [S].
- Enhancing uses an EXP bar fed with Training Arcana and can't fail [S].
- Draw rates are first-draw KR odds [S]: Chalice and Scales 4.55% per skill, Parchment and Compass 16.67%, Bell and Mirror 20%.

### Sets (2-piece and 4-piece, Global list) [S metabot]
- **Magic Armor:** 2pc restores 1,500 MP when MP is at or below 20% (30s cooldown). 4pc gives +1,000 PvE Def while MP is at or above 50%.
- **Primal Vigor:** 2pc gives +60 PvE Atk while HP is at or above 70%. 4pc raises it to +150.
- **Indomitable Dedication:** 2pc gives +5% PvP damage tolerance. 4pc gives +50% PvP tolerance for 5s when you are crowd-controlled, plus +1,000 crit resist (2m30 cooldown).
- **Punishing Overture:** 2pc gives +5% PvE damage tolerance. 4pc gives +100 PvE Atk and +5% boss damage while HP is at or above 70%.
- **Protected Soul:** 2pc gives +5% restoration. 4pc gives +10% status resist and a 10,000 shield for 5s when HP is at or below 30% (2m cooldown).
- The Frenzy and Pure Blood sets are KR-only for now.
- Scales on Global lists only the Punishment, Protection and Indomitability sets [S].

### How to get them
- Transcendence dungeons:
  - Deus Research Base drops Chalice, Compass and Bell.
  - Shattered Arkanis drops Chalice, Parchment and Mirror.
- Also from the battle pass and the coin shop.
- Extract duplicates into Mysterious Crystals, then transmute them into the slot or set you want [S].

## 3. Rings with skills
- Skill lines roll when you **soul-bind** the ring for the first time. That gives 4 properties, and each one can be a skill line (about 20% per property) [C].
  - A ring has 4 to 6 lines; see section 0 [U]. Only your own class's active skills can roll, and a skill can't repeat on the same ring [S].
- **Each ring skill line = +1 level.** The ring's grade and item level don't change this [C/S].
- **Ring pool = 12 active skills per class = that class's Parchment 6 + Compass 6 pool** [C].
  - This matches exactly for 8 classes in our data.
  - **Brawler doesn't match**: 9 of the 12 names differ between gamewith ("Fighter") and the metabot ring page. These are probably translation differences. Use the metabot (Global) names [?].
- Rings that can roll skills [S]:
  - **Gartua Ring:** Unique, item level 70, drops from Eternal/Immortal Gartua.
  - **Berk Ring:** Unique, item level 54, from Krao Cave and Abyssal Forge: Ludra.
  - **Kaira Ring.**
  - **All rings can roll skills** [U].
- Heroic-grade rings are KR/TW only [S].

## 4. Skill level stacking
- Levels from different sources **add up** [S/I]. The sources are:
  - skill points (max 10)
  - Daevanion (up to +4)
  - arcana options
  - ring lines (+1 each)
- The same skill on several cards adds up too [I].
- **Breakpoints at Lv 8 / 12 / 16 / 20 unlock specialties** [C]. One guide reaches 20 as 10 + 4 Daevanion + 4 arcana + 2 rings.
- Unknown: any hard cap on total level, and what +1 level does to damage numbers.

## 5. Global vs KR/TW
- Global has 6 arcana slots. KR/TW have 10 slots.
- Global has fewer sets. Frenzy and Pure Blood are not on Global yet.
- Heroic rings are not on Global.
- All published draw rates are **KR** numbers from NCSoft's 2026-09-30 disclosure. Global/TW odds haven't been published.
- Skill names: gamewith (KR-based) and metabot (Global) use the **same English names** for 8 classes. Brawler is the exception.

## 6. Sources
- https://metabot.gg/en/aion-2/arcana: Global build, per-class pools, sets. Very long page.
- https://metabot.gg/en/aion-2/guides/arcana-guide: mechanics and how to get cards.
- https://metabot.gg/en/aion-2/items/gartua-ring: ring skill pool.
- https://gamewith.ai/aion2/en/arcana/{chalice,scales,parchment,compass,bell,mirror}: all 9 classes with rates. Has an option simulator.
- https://gamewith.ai/aion2/en/soul-engrave-simulator/ring
- https://aion2.gg/database/items/berk-ring-310330051
- https://wikily.gg/aion-2/accessories/kaira-ring/soul-binding
- https://gameplay.tips/guides/aion-2-arcana-card-system-guide.html
- mobalytics returns 403. inven and namu were not fetched.

## 7. Open questions
1. Is the Global Scales pool really all 22 skills?
2. Brawler's official Global skill names, for both cards and rings.
3. Is there a hard cap on total skill level? What does each level do?
4. Metabot's "level by grade" vs the option-count model. This needs an in-game check by the user.

---

## 8. Per-class arcana skill pools (from `research/arcana_skills.json`)
Chalice and Scales can roll any skill below. Ring lines = the Parchment and Compass skills.

### Gladiator

- **Parchment** (active): Keen Strike, Leaping Slam, Overhead Slam, Ankle Slice, Aerial Snare, Ruinous Blow
- **Compass** (active): Rending Blow, Mocking Blade, Rush Strike, Crushing Wave, Sword Aura Rampage, Defiance
- **Bell** (passive): Survival Stance, Blood Absorption, Attack Preparation, Destructive Impulse, Survival Willpower
- **Mirror** (passive): Protection Armor, Identify Weakness, Impact Hit, Experienced Counterstrike, Murderous Burst

### Templar

- **Parchment** (active): Vicious Strike, Poach, Annihilate, Judgment, Debilitating Smash, Punishment
- **Compass** (active): Pummel, Shield Smite, Shield Rush, Warding Strike, Flash Rampage, Defiance
- **Bell** (passive): Enhance Health, Punishing Benediction, Guarding Seal, Insulting Roar, Fury
- **Mirror** (passive): Warding Shield, Ironclad Defense, Impact Hit, Survival Willpower, Block Pain

### Assassin

- **Parchment** (active): Quick Slice, Shadowstrike, Heart Gore, Whirlwind Slice, Shadow Fall, Insignia Explosion
- **Compass** (active): Ambush, Savage Roar, Infiltrate, Flash Slice, Storm Rampage, Defiance
- **Bell** (passive): Heightened Sixth Sense, Apply Poison, Assault Stance, Ambush Stance, Revitalization Contract
- **Mirror** (passive): Exploit Weakness, Rear Smite, Impact Hit, Defense Break, Determination

### Ranger

- **Parchment** (active): Snipe, Snare Shot, Drill Dart, Burst Arrow, Explosion Trap, Tempest Shot
- **Compass** (active): Deadshot, Marking Shot, Suppressing Arrow, Gale Arrow, Arrow Scattershot, Defiance
- **Bell** (passive): Vigilant Eye, Wind Vigor, Hunter's Resolve, Rooting Eye, Revitalization Contract
- **Mirror** (passive): Concentrated Fire, Focused Eye, Unyielding Resolve, Melee Fire, Hunter's Soul

### Sorcerer

- **Parchment** (active): Flame Arrow, Firestorm, Blaze, Frost Burst, Wish of Concentration, Hellfire
- **Compass** (active): Ice Chain, Bittercold Wind, Frost, Winter's Shackles, Flame Scattershot, Defiance
- **Bell** (passive): Fire Mark, Cold Snap, Robe of Cold, Grace of Resistance, Revitalization Contract
- **Mirror** (passive): Robe of Earth, Robe of Flame, Absorb Essence, Grace of Enhancement, Vitality Evaporation

### Spiritmaster

- **Parchment** (active): Cold Shock, Summon: Fire Spirit, Jointstrike: Curse, Summon: Earth Spirit, Dimensional Control, Elemental Fusion
- **Compass** (active): Combustion, Summon: Water Spirit, Soul's Cry, Summon: Wind Spirit, Rapid Scattershot, Defiance
- **Bell** (passive): Spirit Strike, Spirit's Descent, Spirit Revitalization, Spirit Communion, Element Unification
- **Mirror** (passive): Spirit Protection, Corrode, Mental Focus, Consecutive Countercurrent, Revitalization Contract

### Cleric

- **Parchment** (active): Earth's Retribution, Debilitating Mark, Chain of Torment, Condemnation, Radiant Recovery, Bolt
- **Compass** (active): Judgment Thunder, Divine Aura, Light of Regeneration, Healing Light, Lightning Strike Scattershot, Defiance
- **Bell** (passive): Warm Benediction, Empyrean Lord's Grace, Immortal Veil, Prayer of Concentration, Survival Willpower
- **Mirror** (passive): Empyrean Lords' Benediction, Healing Enhancement, Heal Block, Radiant Benediction, Earth's Grace

### Chanter

- **Parchment** (active): Onslaught, Rushing Smash, Wave Blow, Heat Wave Blow, Dark Crush, Spinning Strike
- **Compass** (active): Incandescent Blow, Impactful Crush, Tremor Crush, Recuperation, Gust Rampage, Defiance
- **Bell** (passive): Blessing of Life, Protection Circle, Attack Preparation, Raging Spell, Survival Willpower
- **Mirror** (passive): Crossguard, Inspiring Spell, Impact Hit, Earth's Promise, Wind's Promise

### Brawler

- **Parchment** (active): Combo Strike, Rampage, Chain Fist, Spinning Kick, Explosive Fist, Ascending Strike
- **Compass** (active): Flying Kick, Gale Strike, Typhoon Barrage, Ground Slam, Iron Mountain Charge, Defiance
- **Bell** (passive): Mind Shift, Frontal Breakthrough, Rampage Amplification, Impact Blow, Revitalization Contract
- **Mirror** (passive): Hold the Line, Intimidation, Impact Hit, Colossal Rage, Lightweight
- **Ring pool (metabot names, conflicts with above):** Flurry, Rampage, Chain Fist, Sweeping Kick, Exploding Fist, Ascending Blow, Roundhouse, Whirlwind, Typhoon Flurry, Ground Smash, Shoulder Tackle, Defiance
