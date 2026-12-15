# PREINCARNATION: CEO Status

_Updated 2026-12-14. Main tip at `2f478965` (post-#145 STATUS rewrite; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted. |
| Density path | Not mounted. See ops/DENSITY.md. James-human decision. |
| Tests | package.json has six duplicate `test` keys; last wins (`npm run test:game`). Quarry-creek .js tests never run via `npm test`. #142 open bot-ready. |
| CI / Verify | No open player-facing PRs. Draft STATUS PRs #146–#152 pending. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from #86 (marble tell), #104 (place underfoot), #107 (HP non-scaling), #109 (kitchen, SAVE_VERSION 9), #15 (kit bag), #116 (PWA), #117 (theme map), #127 (spectrum fold), #130–#137 (feel/audio/a11y polish) are vision-aligned and on main.

## Open work

### Draft PRs (pure docs, vision-aligned)
All against base `2f478965`. Recommend close as duplicates after merging one expanded STATUS, or mark the freshest ready + merge once CI green.
- #146 [WIP] Update STATUS.md to expand beyond minimal header
- #147 [WIP] Update CEO status with full nightly matrix for 2026-11-29
- #148 [WIP] Update STATUS.md for 2026-11-30 progress audit
- #149 [WIP] Update STATUS.md for 2026-12-01 QQ-VGEF nightly audit
- #150 [WIP] Update STATUS.md for 2026-12-02 QQ-VGEF progress audit
- #151 [WIP] Update STATUS.md with latest health and PR status
- #152 Update CEO status with December 7 QQ-VGEF audit

### Issues
- **bot-ready #142**: Collapse the six duplicate "test" scripts in package.json; quarry-creek .js tests never run. Priority 1 mechanical fix. No engine/save touch.
- **bot-ready #71**: Outdated (PRs #42/#49/#59 etc. already merged). Recommend close.
- **james-human**: #138 (engine changes #134–#137), #133 (kitchen), #70 (winter variance / weather), #69 (localization), #68 (authenticity), #67 (core loop), #66 (what carries), #65 (art/audio), #64 (second games), #63 (food), #62 (crafting line). Density call remains open.

## QQ-VGEF gap notes (estimated 86–90%)

- Primary Core ~90%: sole plot, 14 winters exact, feel/audio polish landed, skill cap, HP non-scaling.
- Secondary ~75%: a11y comfort present but formal checklist missing; latency/feel harness not yet built.
- Structural ~91%: tests green on game path, but package.json duplicates hide quarry coverage; no Sev1/2.
- Innovation ~88%: Marble Vein sole plot strongly enforced; support packs isolated.

Gaps to 95%+: formal feel/latency probe harness, a11y checklist, audio coherence ledger, #142 package cleanup, James density + #138/#133 decisions.

## Prioritized backlog

1. Merge one expanded STATUS (this PR or #152 after ready) and close draft duplicates.
2. Bot-ready: implement #142 (collapse package.json test keys; preserve all coverage via test:all or explicit scripts).
3. Bot-ready: feel/latency probe harness (isolated, no engine touch).
4. Bot-ready: a11y checklist and audio coherence ledger (docs + optional isolated tests).
5. James-human decisions on density, kitchen, and remaining polish calls.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Until then, this expansion is the living ledger.
