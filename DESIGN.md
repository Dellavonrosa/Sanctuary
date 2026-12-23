# Sanctuary — Game Design

Oddnest Games | 2026-12-23 | Living document

## Vision
A cozy retro-inspired creature collector and real-time dungeon crawler. Viva Piñata-inspired creature ecology is central, with Rune Factory-inspired farming and adventure. Players restore an inherited Sanctuary, attract creatures, care for residents, explore dungeons and discover secrets. Mature themes may appear without explicit adult content.

## Evidence and status
The current index.html identifies itself as Field Test 0.0.228. Initial source inspection confirms a canvas-based game interface, clock with day phases, backpack, equip bar, monster profile and battle-stat UI styling. The remainder of this document records prior design discussions and reported development progress; it is not a complete source audit or a claim that every mechanic works in this build. Verify exact values and implementation before changing systems.

## Established design direction
- The player inherits a neglected Sanctuary from their late father. Tickie introduces the basics and supplies starter items.
- Clear debris, prepare terrain, grow plants and attract wild creatures. Visitors become residents by meeting species-specific conditions.
- Resident creatures have needs, individual behaviors, relationships and combat abilities. Preserve species-specific character and behavior.
- Explore real-time dungeons with a sword and monster support. Combat rooms may lock until enemies are defeated. Major bosses should be distinctive, unique encounters.
- Gems are the currency. Rowan is a traveling merchant selling seeds, tools, terrain packets and decor. Shipping and requests provide income.

## Previously reported mechanics (verify against source)
- Day cycle: 24 real minutes, with 11 minutes each of day and night and one minute each of sunrise and sunset. Menus and dungeons pause the Sanctuary clock.
- New Game and Load Game with three save slots.
- Backpack, equip bar, journal, monster profiles, player XP and level progression.
- Farming: carrots, apple trees, red poppies, mushrooms, reeds, scrap plants and dungeon-derived plants. Terrain packets, shovel-created water and hills, fences, gates, decor and barns.
- Monster care: feeding, petting, picking up, sleep, hunger, play and social behaviors. Visitor and residency conditions vary by species. Hand-fed evolutions and variants are part of the design.
- Dungeon progression includes a forest and ancient desert pyramid; verify current floors, bosses, loot and unlock conditions.

## Creature reference (discussion-derived, not exhaustive)
| Creature | Design notes |
|---|---|
| Pipple | Green starter slime; no tail; attracted by growing food, residency after eating two food items. |
| Spriggle | Peapod creature; vegetable diet and flower-related residency. |
| Mushroom creature | Mushroom habitat and growth requirements. Confirm canonical name. |
| Mournibelle | Twix-owned wendigo-inspired creature; midnight appearance and predatory residency mechanic. Preserve approved design. |
| Rattlesnake creature | Tall grass habitat; distinctive slithering and rattling. Confirm canonical name. |
| Land catfish | Four-legged fish associated with water and reeds. Confirm canonical name. |
| Flame creature | Living flame; confirm canonical name and mechanics. |
| Bronze scrap armadillo | Scrap habitat and scrap plants; D-rank concept. Confirm canonical name. |
| Silgoo | Metallic Pipple evolution associated with Bolt Berries and Rusted Turnips. |

Do not treat this table as a complete Monsterpedia or invent missing names, ranks, stats or conditions. Extract canonical definitions from the game and reconcile with approved references in a later audit.

## NPCs
Tickie: kobold with tiki mask, starter guide and occasional visitor. Rowan: fox traveling merchant with oversized backpack. Fishing NPC: planned fish-themed character with changing skull masks; final implementation pending verification. Do not conflate Brine (planned sea serpent concept) with the fishing NPC without Dell's confirmation.

## Approved next changes
Player customization from the start: male/female bases, female chest variations, shared skeleton and animations, interchangeable hairstyles and clothing, facial textures and expressions. Test before integrating. Pipple is the creature visual prototype. See ROADMAP.md for the approved sequence and future backlog.

## Design boundaries
Respect character ownership, existing approved designs, player choice and original asset creation. No unapproved redesigns or balance changes. Preserve the creature ecology as the game's core identity. Future expansion concepts belong in ROADMAP.md until approved.

## Audit backlog
Inventory all source-defined monsters, plants, items, NPCs, tools, economy values, unlocks, controls, save schema, dungeon rules and known bugs. Record exact values with source references. Reconcile older design notes with current code and manual playtesting before marking implementation verified.
