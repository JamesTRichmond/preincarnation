# PREINCARNATION: CEO Status

_Updated 2026-12-29 (nightly). Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md; James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine/save/route. |
| Tests | test:game green (last reported ~542+). typecheck/build pass. Known: #142 package.json duplicate "test" keys (last wins). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel/audio polish (#134–#137, ground steps, county voices, hit notes) remains under James-human review (#138).

## Open work

### Pull requests (all draft, pure docs STATUS expands)
- #152 (freshest, Dec 7 QQ-VGEF): recommend mark ready + merge once CI green.
- #146–#151: close as duplicates of #152.

### Issues
- **#142** (bot-ready, priority 1): Collapse six duplicate "test" scripts in package.json so last-wins is intentional; ensure quarry-creek *.test.js are discovered. No live impact.
- **#71** (outdated): recommend close; referenced pack PRs merged.
- James-human decisions still open: #138 (keep/gate/revert #134–#137 engine/audio), #133 (county kitchen / SAVE_VERSION 9), density call (ops/DENSITY.md), plus older #70/#67/#66 etc.

## QQ-VGEF gap notes (estimated 86–90%, ~87% weighted)

| Pillar | Weight | Estimate | Notes |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | a11y comfort (#130) and magnify present; no formal checklist. |
| Structural Integrity | 20% | ~91% | Tests green, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong; reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted. |

**Prioritized next:**
1. Land #142 package cleanup (bot-ready).
2. Resolve or park James-human density / #138 / #133.
3. Bot-ready: formal feel-latency probe, a11y checklist, audio coherence ledger.
4. Merge #152 or equivalent STATUS expand; close duplicates.

No vision drift. Density remains James-human. Support packs do not rewrite the live 320×240 engine.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living record; the rewrite will update the tip pointer.
