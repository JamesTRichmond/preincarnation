# PREINCARNATION: CEO Status

_Updated 2026-12-16. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md — James call). |
| Support packs | Isolated beside the walk. No live engine/save/route mounts. |
| Tests / structure | Typecheck/build green historically. #142 package.json duplicate `test` keys remain (last wins; quarry .js never discovered). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel polish (hitstop, ground steps, county voices, strike voices) landed and vision-aligned.

## Open work (2026-12-16)

### Pull requests
- Draft pure-docs STATUS expands: #146–#152. All vision-aligned. Blockers: draft + CI unstable/pending. Recommend mark freshest (#152) ready + merge once green; close #146–#151 as duplicates. No live impact.

### Issues
- **bot-ready #142**: Collapse six duplicate `"test"` scripts in package.json. Priority mechanical hygiene. Preserve full prior coverage.
- **#71**: Outdated (referenced packs merged). Recommend close.
- **james-human**: #138 (engine changes in #134–#137), #133 (county kitchen / SAVE_VERSION 9), density call, plus older design decisions (#70, #65, #64, etc.). These block further Primary Core polish.

### QQ-VGEF estimated band: 86–90% (~87% weighted)
- **Primary Core (50%) ~90%**: Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness.
- **Secondary (20%) ~75%**: Comfort/a11y (#130) and magnify present. Gap: formal a11y checklist.
- **Structural Integrity (20%) ~91%**: Tests green, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
- **Innovation (10%) ~88%**: Sole-plot enforcement strong. Support packs abundant but unmounted.

Gaps unchanged in substance. Next actions to advance toward 95%+: land #142; resolve or park james-human density/#138/#133; add formal feel-probe, a11y-checklist, audio-ledger (bot-ready issues proposed); consolidate STATUS drafts.

## Vision
Intact. No drift. Marble Vein remains the sole plot. One person. Death is a chapter. Density remains James-human.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.
