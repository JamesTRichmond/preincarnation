# PREINCARNATION: CEO Status

_Updated 2026-12-13. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md — James call). |
| Support packs | Isolated under support/grok-*; none mounted into live engine or save. |
| Tests / CI | Historically green. #142 open: package.json has six duplicate "test" keys (last wins = test:game); earlier quarry and other suites not always discovered by npm test. |

## QQ-VGEF Gap Matrix (2026-12-13 estimate)

Weighted band: **86–90%** (~87%).

| Pillar | Weight | Estimate | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap on death, marble tell + lantern gate, hitstop, ground steps, county second lines, optional kitchen all landed. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Comfort settings (#130) and magnify path (#111) present. Gap: formal a11y checklist and verification. |
| Structural Integrity | 20% | ~91% | Typecheck/build/tests green in prior runs. Tech debt: #142 package duplicates, seven open draft STATUS PRs (#146–#152), outdated #71. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong (theme.ts, #127). Reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted pending density. |

## Open work

- **Draft STATUS PRs** #146–#152: all pure docs expands. Recommend mark freshest ready + merge once CI green, or close duplicates. Current main STATUS is minimal and cites older tip.
- **#142** (bot-ready): Collapse duplicate "test" scripts in package.json so all intended suites (including quarry-creek) run. Preserve coverage; do not reintroduce last-wins behavior.
- **#71** (bot-ready, outdated): Recommend close — listed support-pack PRs have since merged.
- **James-human**: #138 (engine changes in #134–#137), #133 (kitchen), density mount call, and older design decisions (#70, #65, etc.).

## Prioritized next actions

1. Land #142 package.json cleanup (bot-ready).
2. Formal feel/latency probe, a11y checklist, and audio coherence ledger (new bot-ready issues proposed).
3. James decisions on density and residual engine approvals.
4. Close or merge the draft STATUS PRs so living STATUS advances cleanly.

No vision drift. Density remains James-human. Support packs stay beside the walk until approved.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR will be overwritten by the auto-rewriter unless the writer is adjusted.
