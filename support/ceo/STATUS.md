# PREINCARNATION: CEO Status

_Updated 2026-12-27T02:14:00Z. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. Density unmounted. |
| Density path | Not mounted. See ops/DENSITY.md. James-human decision. |
| wintersPassed | Fixed at 14 in rules.ts. |
| Skill on death | Caps to remaining non-crown ranks. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place (×1.35 once).
- Death advances exactly 14 winters. No live location or weather tax (per #78).
- Marble Vein tell keeps the lantern gate.
- Install shell is /manifest.webmanifest + /sw.js; does not cache the save.
- Support archives stay isolated beside the walk.
- package.json still has six duplicate "test" keys (last wins = test:game). #142 is the cleanup.

## Open work

### Pull requests (all draft, pure docs)
- #152 Update CEO status with December 7 QQ-VGEF audit (freshest Dec 7)
- #151 [WIP] Update STATUS.md with latest health and PR status
- #150 [WIP] Update STATUS.md for 2026-12-02 QQ-VGEF progress audit
- #149 [WIP] Update STATUS.md for 2026-12-01 QQ-VGEF nightly audit
- #148 [WIP] Update STATUS.md for 2026-11-30 progress audit
- #147 [WIP] Update CEO status with full nightly matrix for 2026-11-29
- #146 [WIP] Update STATUS.md to expand beyond minimal header

Recommendation: mark one freshest ready after CI green and merge; close the rest as duplicates. This PR (#new) supersedes them for the 2026-12-27 tip.

### Issues
- **bot-ready #142**: Collapse the six duplicate "test" scripts in package.json so quarry-creek .js tests run. Priority 1 mechanical. Do not touch engine/save.
- **james-human #138**: Decide keep/gate/revert live engine changes from #134–#137 (audio, dialogue, lunge, sip, grave, spawn mercy).
- **james-human #133**: Decide keep/gate/remove the county kitchen (SAVE_VERSION 9, pause overlay).
- **james-human #70**: Confirm 14-winter exact (code already fixed) and real location/weather (dropped in #78).
- **#71**: Outdated (many listed PRs already merged). Recommend close.
- Other james-human: #69 localization, #68 authenticity, #67 core loop/seam, #66 what carries across death.

## QQ-VGEF gap notes (estimated 86-90% band, ~87% weighted)

| Pillar | Estimate | Notes |
|---|---|---|
| Primary Core | ~90% | Feel, progression, tell, exact 14 winters, skill cap live. |
| Secondary | ~75% | A11y comfort present; formal checklist and latency harness still open. |
| Structural | ~91% | Tests green on test:game; #142 package duplicates remain. |
| Innovation | ~88% | Sole Marble Vein plot strong; density unmounted by design. |

Gaps to 95%+: formal feel/latency probe harness, a11y checklist, audio coherence ledger, #142 cleanup, James decisions on density/#138/#133.

## Durable facts

- Main tip stable since 2026-11-24 STATUS rewrite after #145.
- No new commits, no open non-docs PRs.
- Vision intact. No drift.
- Support packs isolated. No live engine/save touch without explicit approval.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. If this SHA is not the tip, the script has not run since the last merge.
