# Sanctuary — Architecture

2026-12-23 | Initial audit, not a complete technical specification

## Verified baseline
Source: index.html on development, blob ab692eb28860c66f0fd480b2f7c98ebf7bbe1280. Title: Sanctuary Field Test 0.0.228. Inspected lines 1–500. The entry file combines HTML, CSS and inline JavaScript. It contains a canvas, DOM clock, inventory/backpack and equip bar, monster profile dialog and battle UI. Inline script starts at line 383; item definitions begin at 386, crop definitions at 406. Later inspected lines append item IDs using items.length and define crop helpers and procedural geometry functions (combTree225, shape and point calls). Preserve item ordering and IDs until save references are understood. The renderer implementation, full dependency graph and save schema have not yet been verified.

## Proposed target structure (not created)
- index.html: application entry and static hosting shell.
- src/core/: boot, clock, state, input, rendering interfaces.
- src/systems/: farming, inventory, creature care, AI, combat, dungeons, NPCs, saving.
- src/ui/: menus, HUD, character creator.
- data/: stable creature, item, crop and NPC definitions.
- assets/: original models, textures, animations, audio and fonts.
- scenes/: Sanctuary, isolated visual test environment, character creator, dungeon zones.
- tests/: repeatable regression checks and fixtures.

Names and boundaries are proposals; adapt after full audit. Keep GitHub Pages compatibility using relative paths and a static deployable entry. Use a local HTTP server for module testing when needed; do not assume file:// remains supported.

## Migration sequence
1. Preserve main and identify a recoverable baseline. Record current controls, save/load behavior and representative gameplay tests.
2. Audit all scripts, state, renderer, event listeners, item/species IDs, dependencies, embedded assets and persistence. Map initialization order and cross-system coupling.
3. Create a feature branch and isolated test environment. Extract low-risk modules incrementally, preserving behavior and identifiers. Avoid a wholesale rewrite without approval.
4. Establish shared player rig/animation interfaces and a reusable creature asset/behavior interface. Validate the player and Pipple prototypes before scaling.
5. Separate original assets and data from logic. Introduce stable IDs and versioned save migrations only after testing old saves. Load assets and zones on demand where justified by profiling.
6. Run regression checks, review and merge to development; release to main only after approval.

## Regression gates
Boot, new/load game, clock, inventory, farming, visitor/resident lifecycle, movement, combat, dungeon transitions and save compatibility. Test representative browsers and performance; record actual results. No tests have been run as part of this documentation commit.

## Constraints
Do not upload third-party reference archives, credentials or private data. Keep production assets original. Evaluate large binary storage and Git LFS separately from GitHub Pages deployment; do not assume LFS pointers can serve game assets. Avoid premature engine replacement or new dependencies. No code, directories or build configuration changed by this document.
