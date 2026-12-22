# PREINCARNATION: CEO Status

_Updated 2026-12-21. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md — James-human). |
| Support packs | Isolated; no unintentional live engine/save/route touch. |
| Tests | Previously green (test:game ~542+); #142 package.json duplicates mean some .js tests not always discovered. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift.

## Open work

- Draft PRs #146–#152: all pure docs STATUS expansions against current tip. Recommend mark freshest (#152) ready + merge once CI green; close others as duplicates. mergeable_state unstable / CI pending on drafts.
- #142 (bot-ready, priority): Collapse six duplicate `"test"` keys in package.json; ensure quarry-creek `*.test.js` (or rename to .mjs) are discovered. Last key wins today.
- #71 (bot-ready): Outdated (referenced packs merged). Recommend close.
- James-human: #138 (engine changes in #134–#137), #133 (kitchen / SAVE_VERSION 9), density call, plus older decisions (#70, #65, etc.).

## QQ-VGEF estimated band 86-90% (~87% weighted)

- Primary Core (50%): ~90% — core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness.
- Secondary (20%): ~75% — a11y comfort (#130) and magnify present; no formal checklist.
- Structural Integrity (20%): ~91% — tests green, typecheck/build pass historically. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
- Innovation (10%): ~88% — sole-plot enforcement strong, reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted.

## Prioritized next actions

1. Land #142 package.json cleanup (bot-ready).
2. Resolve or park James-human density / #138 / #133.
3. Add formal feel-probe, a11y-checklist, audio-ledger (bot-ready issues proposed).
4. Merge one STATUS expand (#152 preferred) and close duplicates so the living file stays current.
5. Auto-rewrite continues; consider durable writer if expansions should survive merges.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.
