# PREINCARNATION: CEO Status

_Updated 2026-12-22. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). No commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density path not mounted (James-human; see ops/DENSITY.md). |
| Support packs | Isolated under support/grok-*; none mounted into live engine/save/route. |
| Tests | test:game green (glob covers *.test.ts / *.test.mjs). package.json has six duplicate "test" keys (last wins = test:game). #142 open. |

## QQ-VGEF progress (estimated)

Band 86–90% (~87% weighted). Primary Core ~90% (core loop, skill cap, marble tell, hitstop, ground steps, county voices solid; gap: formal feel/latency probe). Secondary ~75% (a11y comfort + magnify present; no formal checklist). Structural ~91% (tests green, no Sev1/2; debt: #142 duplicates, draft STATUS PRs, outdated #71). Innovation ~88% (sole-plot strong, reincarnation-as-chapter unique). Gaps unchanged in substance.

## Open work

- Open PRs: draft #146–#152 (all pure docs STATUS expands against current tip; recommend mark #152 ready + merge once CI green, close #146–#151 as duplicates).
- #142 (bot-ready): collapse six duplicate "test" scripts in package.json so quarry-creek *.test.js run and last-wins does not hide coverage.
- #71 (outdated): recommend close; listed packs merged or resolved.
- James-human: #138 (ratify or gate #134–#137 engine audio/feel), #133 (kitchen overlay + SAVE_VERSION 9), density call, #70/#69/#68/#67/#66 and related decisions.

## Prioritized next

1. Land #142 package cleanup (mechanical, no engine/save).
2. Resolve or park James-human density / #138 / #133.
3. Bot-ready mechanical polish: feel/latency probe harness, a11y checklist, audio coherence ledger (issues created this cycle).
4. Merge freshest STATUS expand once ready + green.

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. The expansion above records the living state beyond the minimal header.
