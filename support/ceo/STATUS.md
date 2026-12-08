# PREINCARNATION: CEO Status

_Updated 2026-12-08. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density path unmounted (ops/DENSITY.md — James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine or save. |
| Tests / typecheck / build | Green on tip. Known pre-existing: #142 package.json duplicate "test" keys (last wins; quarry-creek .js tests not reliably discovered). |

## QQ-VGEF gap matrix (2026-12-08 audit)

Estimated band **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap on death, marble tell (lantern gate), hitstop/feel, ground steps, county voices solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | A11y comfort (#130) and magnify present. Gap: formal a11y checklist. |
| Structural Integrity | 20% | ~91% | Tests green overall, no Sev1/2. Tech debt: #142 package duplicates; open draft STATUS PRs #146–#152; #71 outdated (packs already merged). |
| Innovation | 10% | ~88% | Sole-plot enforcement strong (theme.ts, #127). Reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted (density James-human). |

**Weighted estimate: ~87%.** No vision drift. Density remains James-human.

## Open work

- Open PRs: all draft pure-docs STATUS expands (#146–#152). Recommend mark freshest ready + merge once CI green, or close duplicates. Status-only; no live impact.
- #142 (bot-ready): Collapse six duplicate "test" scripts in package.json so quarry-creek .js tests run reliably.
- #71 (bot-ready, outdated): Recommend close — referenced packs already merged.
- James-human: #138 (engine changes in #134–#137), #133 (county kitchen / SAVE_VERSION 9), density call, plus older design decisions (#70, #65, etc.).

## Prioritized next actions

1. Land #142 package.json cleanup (bot-ready, preserves all prior test coverage).
2. Create/land formal feel-latency probe harness (bot-ready, no engine change).
3. Formal a11y checklist + audio coherence ledger (bot-ready, docs/tests only).
4. Resolve or park James-human density / #138 / #133 calls.
5. Close or merge overlapping STATUS draft PRs; keep living STATUS current.

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Marble Vein remains the sole plot. One person. No romance, party, or core crafting.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.
