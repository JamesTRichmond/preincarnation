# PREINCARNATION: CEO Status

_Updated 2026-12-10T21:12:00Z. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density path not mounted (James-human). |
| Support packs | Isolated under support/grok-*; none mounted on live walk, engine, or save. |
| Tests | test:game green (prior 542+); typecheck/build pass. #142 package.json duplicates remain (last "test" key wins; quarry .js not always in glob). |

## QQ-VGEF estimated band 86-90% (~87% weighted)

- **Primary Core (50%) ~90%**: core loop, exact 14 winters, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness.
- **Secondary (20%) ~75%**: a11y comfort and magnify present; no formal checklist.
- **Structural Integrity (20%) ~91%**: tests green, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
- **Innovation (10%) ~88%**: sole-plot enforcement strong; reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted.

Gaps unchanged in substance. No vision drift.

## Open work

- **Draft PRs #146–#152**: pure docs STATUS expands (vision-aligned). Recommend mark freshest (#152 or this branch) ready + merge once CI green; close earlier duplicates. Held: draft + CI unstable/pending. mergeable_state unstable on most.
- **#142** (bot-ready, priority 1): Collapse six duplicate "test" scripts in package.json so quarry-creek .js tests run under npm test. Mechanical, no live touch.
- **#71** (bot-ready): Outdated (referenced packs merged). Recommend close.
- **James-human**: #138 (ratify or revert #134–#137 engine audio/feel), #133 (kitchen overlay decision), density path (ops/DENSITY.md), #70/#69/#68/#67/#66 and related decisions.

## Prioritized next actions

1. Land #142 package cleanup (bot).
2. Resolve or park James-human density / #138 / #133.
3. Create and land bot-ready issues for formal feel/latency probe harness, a11y checklist, and audio coherence ledger (no engine.ts/save touch without approval).
4. Close or merge STATUS draft duplicates once one is green.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.

No vision drift. Density remains James-human. Support packs stay optional.