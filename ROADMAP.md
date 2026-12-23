# Sanctuary — Roadmap

Oddnest Games | 2026-12-23 | Living document

## Current priorities (approved)
1. Visual overhaul and modular development foundation.
2. Fishing.
3. Complete the dungeons and main story.

Add monsters as needed during these milestones. Avoid feature creep until the core priorities are complete.

## Milestone 1: Visual overhaul
- [ ] Preserve the playable main build and inspect the existing engine before modularizing it.
- [ ] Study the complete original style guide and labeled references (reference use only).
- [ ] Approve detail-free male and female base turnaround sheets, including female flat and fuller chest options.
- [ ] Model and rig both bases using a shared skeleton and animation library; test in a separate environment.
- [ ] Model hair and clothing; texture and animate faces; test customization in a prototype character creator. Check clipping, deformation and subtle chest motion where appropriate.
- [ ] Redesign Pipple and approve his reference sheet.
- [ ] Model, texture and animate Pipple; test in the same prototype.
- [ ] Obtain approval of the player and creature visual foundations.
- [ ] Redesign NPCs and existing monsters.
- [ ] Redesign plants.
- [ ] Rework world textures and environmental visuals.
- [ ] Integrate approved assets and regression-test the game.

## Milestone 2: Fishing
Design and implement fishing, rod progression, fish creatures and relevant NPC interactions. Review earlier design notes before locking requirements. Brine and the fishing NPC are planned concepts; confirm their final roles and requirements before implementation.

## Milestone 3: Dungeons and story
Complete the planned dungeon progression, unique bosses, story and secrets. Review existing implementation before determining remaining work. The shadow conductor boss concept uses damaging red notes and sword-reflectable blue notes, with three successful reflects ending an invulnerability phase and a repeat near half health. Intended music: The Waltz That Forgot Time. Final boss name and other details remain subject to approval.

## Long-term expansion ideas (not implementation commitments)
- A creature roster potentially exceeding 1,000 species, each with considered design and behavior.
- Expanded Sanctuary plots and independently loadable world zones.
- A rebuildable village with permanent residents, including Tickie, Rowan and potentially Brine; additional townsfolk and daily schedules.
- Marriage and spouse interactions with monsters; optional crop assistance using seeds left in a chest near a plot.
- Bug catching.
- Repeatable mystery dungeons assembled using crafted runestones that influence biome, monsters, boss and hazards.
- Cooking, a customizable small house, possible barn interiors, breeding, additional biomes and secret monsters.

These are a creative backlog, not a promise of scope, dates or release order. Each approved expansion should receive its own design, prototype, testing and refinement cycle.

## Development gates
Keep main playable. Work on development and isolated feature branches. Obtain approval before advancing visual phases or integrating major features. Update HANDOFF.md and CHANGELOG.md after meaningful changes. See AGENTS.md for standing rules.

## Status and evidence
The repository and development branch exist. This roadmap records agreed direction from discussions, not a verified audit of current source code. Checkboxes represent future work; no game code is changed by this document.
