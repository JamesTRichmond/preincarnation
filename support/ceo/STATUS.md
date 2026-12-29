# PREINCARNATION: CEO Status

_Updated 2026-12-28. Main tip at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density path not mounted (ops/DENSITY.md; James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine or save. |
| Tests / CI | Typecheck/build expected green. Known pre-existing: package.json has six duplicate `test` keys (last wins = `npm run test:game`); quarry-creek .js tests not always discovered. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift. Sole plot enforced. One person. No romance/party/core crafting.

## Open work

### Pull requests (all draft, pure docs STATUS expands)
- #152 (freshest, Dec 7 QQ-VGEF audit): mergeable clean. Recommend mark ready + merge once CI green.
- #146–#151: overlapping STATUS drafts. Recommend close as duplicates after #152 lands, or mark one ready.

### Issues
- #142 (bot-ready, priority 1): Collapse the six duplicate "test" scripts in package.json so all coverage runs (including quarry-creek). Last key wins today.
- #71 (outdated): Recommend close; referenced support packs have been merged.
- James-human decisions still open: #138 (engine changes in #134–#137), #133 (county kitchen / SAVE_VERSION 9), density call, plus older #65–#70 etc.

## QQ-VGEF estimated band: 86–90% (~87% weighted)

- **Primary Core (50%) ~90%**: Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness.
- **Secondary (20%) ~75%**: a11y comfort and magnify present; no formal checklist.
- **Structural Integrity (20%) ~91%**: tests green when run, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
- **Innovation (10%) ~88%**: sole-plot enforcement strong; reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted.

Gaps unchanged in substance. Path to 95%+ requires landing #142, formal feel/latency/a11y/audio probes, and James decisions on density and live touches.

## Prioritized backlog

1. Land #142 package.json test cleanup (bot-ready, mechanical, no live touch).
2. Resolve or park James-human density / #138 / #133 calls.
3. Create and land bot-ready issues for: feel/latency probe harness, a11y checklist, audio coherence ledger (no engine.ts/save touch without approval).
4. Merge freshest STATUS draft (#152) or close the set; keep living STATUS current.
5. Continue optional support-pack hygiene only if density path is approved.

## Durable facts

- Main tip stable at 2f478965 since 2026-11-24.
- CEO automations (nightly-ceo, qq-vgef-progress) active.
- Vision Checklist holds on every open PR and recent merge.
- Auto STATUS rewrite via scripts/write-ceo-status.mjs runs on merge to main.

No vision drift. Density remains James-human. The job continues.
