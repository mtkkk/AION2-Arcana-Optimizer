# Arcana Simulator: design spec (agreed with user 2026-12-17)

Output: `C:\Claude\AION2\arcana-simulator.html`. One self-contained file: three.js from a CDN via import map, with all data inlined. AION 2 **Global**. Game facts are in `KNOWLEDGE_BASE.md`, and the data is in `research/arcana_skills.json`.

## Data rules
- **Class:** 9 classes. Each has 22 skills.
  - **Active** (12) = the skills in its Parchment and Compass pools.
  - **Passive** (10) = the skills in its Bell and Mirror pools.
  - Use the card skill names from `arcana_skills.json` for every class, Brawler included, so cards and rings stack under the same name.
- **Slots and their pools:** Chalice = all 22, Scales = all 22, Parchment = its 6, Compass = its 6, Bell = its 5, Mirror = its 5.
- **Card:** always Unique +5.
  - It has exactly **4 different skills** from its slot's pool.
  - Each skill level is **1 to 4**, and the four levels **add up to exactly 9**.
  - Each card has a **set**: Magic Armor, Primal Vigor, Indomitable Dedication, Punishing Overture or Protected Soul.
  - The UI must make invalid cards impossible:
    - no skill can go above 4 or below 1
    - show the points left (9 minus the sum)
    - an incomplete card is flagged and left out of calculations
- **Ring:** has **4, 5 or 6 lines**, chosen by the player.
  - A regular Unique has 4 lines + 1 Philosopher's Stone. A crafted ring has 5 + 1.
  - Each line is one **active** skill of the class (worth +1) or "— (stat)", meaning no skill.
  - **No skill can repeat on the same ring.** Two different rings can share a skill.
- **Set bonuses** (2pc / 4pc):
  - Magic Armor: 1,500 MP when MP is at or below 20% / +1,000 PvE Def while MP is at or above 50%
  - Primal Vigor: +60 / +150 PvE Atk while HP is at or above 70%
  - Indomitable Dedication: +5% PvP damage tolerance / +50% PvP tolerance for 5s on CC, +1,000 crit resist
  - Punishing Overture: +5% PvE damage tolerance / +100 PvE Atk, +5% boss damage
  - Protected Soul: +5% restoration / +10% status resist, 10k shield at 30% HP
  - Because 6 cards can complete only one 4-piece, a set's 4pc bonus and its 2pc bonus both count when you have 4 or more of it.

## Inventory (what the player owns)
- The player can own any number of cards per slot and any number of rings.
- Each **card** has a mode:
  - **Pinned:** it must be equipped, and its levels stay as entered.
  - **Keep levels** (the default): the app may swap it for another owned card in the same slot. Its levels stay as entered.
  - **Reroll levels:** it can be swapped, and the app may redistribute its 9 points across the **same 4 skills** (1 to 4 each). The skills themselves never change.
- Each **ring** has a **Pinned** toggle, so it is always equipped.
  - Each ring line has its own **lock** toggle.
  - An unlocked line can be rerolled into any active skill that is not already on that ring.
- **Equipped set:** 1 card per slot (a slot can be left empty if the player owns no card for it) and 2 rings.

## Goals
- Per skill, the player can enter:
  - **Base level:** skill points plus Daevanion, 0 to 14, default 0.
  - **Target total level:** optional, with quick buttons for 8, 12, 16 and 20.
  - **Priority weight:** 0 to 5. The default is 1 when a target is set, otherwise 0.
- Optional "require set" filter: for example, Primal Vigor 4pc.
- Total level for a skill = base + the arcana levels on equipped cards + the matching lines on the 2 equipped rings.

## Optimizer
- For each candidate equipment set (a choice of card per slot plus a pair of rings, with pinned items forced and the set filter applied):
  - Fixed levels come from "Keep levels" and "Pinned" cards and from locked ring lines.
  - Free resources come from two places:
    - Each "Reroll levels" card gives its 4 skills 1 point each, plus 5 extra points. A skill can take at most 3 of those extra points.
    - Each unlocked ring line gives 1 point to any active skill not already on that ring (counting its locked lines and its other new lines).
  - Assign the free resources with a **min-cost flow** (small graph).
    - Each unit a skill receives is valued as follows:
      - Up to its target: worth `1000*w`, where w = max(weight, 1) for skills with a target.
      - Above its target: worth 0.
      - For a skill with no target: worth `w` (its weight).
    - A small cost `eps` is added when a unit differs from the current state. On a card, that means a point moved away from its current level. On a ring, that means a line gets a different skill than it has now (a stat line counts as a change). This keeps existing rolls when there's a tie.
- Rank the results by:
  1. Smallest weighted deficit, `sum w*max(0, target-total)`.
  2. Fewest changes: ring lines rerolled plus card points moved.
  3. Highest priority score, `sum w*min(total, target or inf)`.
- Show the top 10. If no result reaches every target, show the closest ones and label them "targets not reached".
- Search size:
  - Search every combination when the number of combinations is at most about 200k.
  - Otherwise use a local search (start from the best card per slot, then try single swaps, with random restarts) and warn the player that the results are approximate.
  - Run in chunks so the UI stays responsive, with a progress bar.

## UI
1. **Class picker.**
2. **Inventory:**
   - Cards are grouped by slot. To add a card, pick its slot, set, 4 skills (dropdowns from the slot pool with no duplicates) and levels (steppers that enforce the limits), then its mode.
   - Rings: pick the line count (4, 5 or 6), then a skill dropdown and lock toggle per line, plus the Pinned toggle.
3. **Goals:** the skill table (base, target, weight), with breakpoint markers at 8, 12, 16 and 20.
4. **Calculate**, then a results list. For each result:
   - the equipped cards, with new levels highlighted
   - the rings, with rerolled lines highlighted
   - per-skill totals against targets
   - the set bonuses
   - the change count
5. **three.js scene** (removed on 2026-12-17 at the user's request; ignore this item):
   - Shows the current or selected result: 6 cards fanned in an arc (canvas-texture faces with slot, set colour and the 4 skills with level pips) and 2 rings (torus meshes, one glowing gem per skill line).
   - Hovering tilts a card.
   - Clicking a result animates the cards into place.
6. **Persistence:** save to localStorage automatically, plus Export/Import JSON.
- Dark fantasy styling. No external assets other than the three.js CDN.
