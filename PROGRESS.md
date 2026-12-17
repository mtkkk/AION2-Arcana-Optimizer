# AION2 Arcana Simulator — Progress

Goal: single HTML file (three.js visuals) where the user picks 2 rings + 6 arcana cards (each with skills) for their class, playing the GLOBAL version of AION 2.

## Phases
- [x] 1. Create `C:\Claude\AION2` folder
- [x] 2. Research arcana system mechanics + global vs KR/TW differences -> `research/01_arcana_system.md`
- [x] 3. Research per-class card -> skill mapping -> `research/02_*.md`
- [x] 4. Assemble `KNOWLEDGE_BASE.md`
- [x] 5. Report findings to user; user corrected facts (KB section 0) and agreed design -> `DESIGN.md`
- [x] 6. Build `arcana-simulator.html` per DESIGN.md (core exposed as `window.ArcanaCore`)
- [x] 7. Browser-test limits, rings, optimizer (fixed: nested DOM children, unused ring lines being filled/counted as rerolls)
- [x] 8. Round 2 (2026-12-17): Cinzel+Inter styling, class icon bar (metabot.gg icons, `research/class_icons.json`), game slot order Chalice/Parchment/Compass/Bell/Mirror/Scales, state saved to localStorage + URL hash (survives refresh)
- [x] 9. Round 3: card/ring tiles (art, +5 badge, set select, Pin/Keep/Reroll segmented, clickable level pips), icon skill picker popover, actives orange / passives blue, icons from metabot (`research/images.json`, inlined as IMG)
- [x] 10. Round 4: removed the 3D scene, rebuilt the results panel (option tabs, a 'What to do' reroll list, an equip grid with old to new levels, stacked level bars, set bonuses), drag to reorder card lines, Scales limited to 3 sets, descriptions for the cards and rings sections
- [x] 11. Round 5: modes renamed Must use / As is / Reroll, ring "Must use" explained, one base level for all skills (per-skill override), drag sentence removed
- [x] 12. Round 6: base for all skills defaults to 14; "New cards to suggest" (0-6) designs transmute targets when owned cards fall short (greedy per slot, fewest chosen skills; Primal Vigor and Magic Armor choose only 2)
- [ ] 13. User checks round 6 in a real browser (preview pane blocks the three.js CDN) + feedback round

## Resume point
Check which `research/*.md` files exist; continue from the first unchecked phase.
