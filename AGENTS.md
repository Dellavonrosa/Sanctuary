# Sanctuary — Development Handbook

Oddnest Games | Living document | 2026-12-23

## Authority and collaboration
Dell directs game design and approves changes. Twix contributes art and creative direction; respect her ownership of her characters. Silverwind (Silvy) assists with design, implementation, documentation and testing. Distinguish approved decisions from proposals. Ask before changing established character designs or expanding scope. Never invent test results or claim work is complete without evidence.

## Session workflow
Read this file, HANDOFF.md, ROADMAP.md, DESIGN.md, STYLE_GUIDE.md and ARCHITECTURE.md when available. Inspect relevant source files before editing. Confirm the current task and preserve unrelated functionality. Work in small reviewable changes; prototype risky changes separately. Test, report actual results and remaining issues, then update documentation and CHANGELOG.md. Update HANDOFF.md at each session boundary with the branch, commit, completed work, blockers and next step.

## Branch and release policy
Keep main playable. Use development for integration and feature branches for isolated work once those branches are established. Do not merge unfinished prototypes into main. Preserve the existing playable build and save compatibility where feasible; document migration needs. Never commit credentials, private data or third-party reference archives. Review changes before publishing.

## Visual standards
Low-poly does not mean low-effort. Aim for late-1990s PS1/N64 craftsmanship with modern freedom: intentional silhouettes, coherent anatomy, thoughtful topology and textures, smooth animation and appropriate lighting. Avoid generic primitive assemblies and arbitrary polygon limits. Third-party reference material is for study only; create original production assets. The original style guide and approved reference sheets take precedence over this summary.

## Approved overhaul sequence
1. Study the complete style guide.
2. Create detail-free male and female base turnaround sheets, including flat and fuller chest options for the female base.
3. Model and rig the bases with a shared skeleton and animation library; test in a separate environment.
4. Model hair and clothing, texture and animate faces; test in a prototype character creator, including clipping and deformation.
5. Redesign Pipple, approve his turnaround sheet, model and animate him, then test in the same prototype.
6. After approval, redesign NPCs and monsters, then plants, then world textures.

## Scope and architecture
Immediate priorities are visual overhaul, fishing, and completing dungeons and story. Future ideas are not approved implementation tasks. Favor modular code, data-driven creature definitions, reusable behavior systems and independently loadable assets and zones. Inspect the current engine before choosing implementation details. Preserve established gameplay unless a change is approved.

## Quality gates
Check character accuracy, movement, animation, gameplay regressions, performance and save/load behavior as applicable. Distinguish automated checks from manual playtests. Do not advance an overhaul phase until Dell approves it. Record known limitations rather than hiding them.

## Documentation status
This initial handbook is based on agreed development direction, not a fresh audit of the game source or original reference archive. Other documentation and branch setup remain pending. Revise this handbook as verified decisions evolve.
