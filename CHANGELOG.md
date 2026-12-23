# Sanctuary — Changelog

Oddnest Games

Record player-facing changes, technical changes, fixes, known issues and actual verification results here. Keep unreleased work separate from published builds. Documentation commits do not increment the game version by themselves.

## Unreleased — development
### Documentation — 2026-12-23
- Established development handbook (AGENTS.md; inherited from main, a2ecae1).
- Created development branch and roadmap (fd7c6e0).
- Established gameplay design baseline (8fb4b0f).
- Established visual standards and third-party reference policy (3488bae).
- Established living session handoff (22a9bd3).
- Recorded initial architecture audit and proposed modular migration (952ff99).
- Established this changelog.

### Verification
- Source title and first 500 lines inspected during documentation work.
- No gameplay changes, production assets or save migrations introduced by these documentation commits.
- No runtime regression tests performed during this documentation setup.

### Outstanding
- Complete source and save-format audit.
- Complete visual reference study.
- Establish isolated visual prototype following ROADMAP.md.

## 0.0.228 — existing field-test baseline
The repository's index.html identifies itself as Sanctuary Field Test 0.0.228. This is the baseline for future tracked development. Exact release date, changes from earlier builds and full feature inventory have not been independently established. Do not reconstruct historical release notes from assumptions.

## Future entry format
For each release or meaningful development milestone, record version/date, Added, Changed, Fixed, Removed (if applicable), save compatibility, known issues and actual tests. Link relevant commits when useful. Move unreleased entries into a versioned section only when that release is approved. Keep HANDOFF.md focused on the next actionable step.
