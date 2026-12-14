# PREINCARNATION: CEO Status

_Updated 2026-12-13. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md; James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine. |
| Tests / CI | Typecheck/build expected green. #142 open: six duplicate `test` keys in package.json (last wins = test:game; quarry .js tests not always discovered). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift.

## Open PRs (all pure docs STATUS expands; draft)

- #146–#152: overlapping STATUS expansions against current tip. Recommend mark #152 (freshest Dec 7 audit) ready + merge once CI green, or close #146–#151 as duplicates. All vision-aligned. No live impact.

## Open issues

- #142 (bot-ready, priority): Collapse the six duplicate "test" scripts in package.json so quarry-creek .js tests run under the canonical test script.
- #71 (outdated): Recommend close; referenced support packs have been merged.
- James-human: #138 (engine changes in #134–#137), #133 (county kitchen / SAVE_VERSION 9), density call, plus older design decisions (#70, #69, #68, #67, #66, #65, #64, #63, #62).

## QQ-VGEF estimated band 86-90% (~87% weighted)

| Pillar | Weight | Estimate | Notes |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | a11y comfort (#130) and magnify present; no formal checklist. |
| Structural Integrity | 20% | ~91% | Tests green when run correctly, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong; reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted. |

Gaps: #142 package cleanup; formal feel/latency probe; a11y checklist; audio coherence ledger; James density/#138/#133 decisions.

## Prioritized next

1. Land #142 package.json collapse (bot-ready).
2. Resolve or park James-human density, #138, #133.
3. Create and land bot-ready issues for feel-probe harness, a11y checklist, audio coherence ledger (no engine.ts/save touch without approval).
4. Merge freshest STATUS draft (#152) or close duplicates; keep living STATUS current.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Preserve expansions by merging this PR before the next auto-rewrite, or update the writer.
