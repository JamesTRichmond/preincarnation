# PREINCARNATION: CEO Status

_Updated 2026-12-21. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite 2026-11-24; stable since)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 (src/game/types.ts) |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 Canvas. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md — James call). |
| Tests | package.json has duplicate "test" keys (last wins = test:game). #142 open to collapse. |
| Open PRs | #146–#152 all draft pure-docs STATUS expands. No live-engine PRs. |
| Issues | #142 bot-ready (package.json). #71 outdated. Multiple james-human decision calls open. |

## QQ-VGEF Gap Matrix (estimated 2026-12-21)

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Walk, combat feel (hitstop, step audio, tell lengths, skill cap, kitchen optional, marble tell) solid. Gap: formal feel/latency probe harness. Density call pending. |
| Secondary | 20% | ~75% | Comfort/a11y settings live. Gap: formal checklist and remaining focus/contrast polish. |
| Structural Integrity | 20% | ~91% | Tests green on test:game. Tech debt: package.json duplicates (#142). Draft PR clutter. No Sev1/2. |
| Innovation | 10% | ~88% | Strong sole-plot enforcement, reincarnation as chapter, Marble Vein tell. No second-plot drift. |
| **Weighted** | 100% | **~87%** | Band 86–90%. |

## Prioritized next actions

1. Close or mark-ready the duplicate STATUS draft PRs (#146–#151); merge freshest once CI green.
2. Bot-ready: collapse package.json test scripts (#142).
3. Bot-ready: feel/latency probe harness (Primary Core).
4. Bot-ready: a11y checklist (Secondary).
5. James-human: density mount call, remaining open decisions (#138, #133, etc.).

## Still true

- Enemy max HP does not grow with cycle.
- Skill on death stops at remaining ranks.
- Lantern gate on marble tell preserved.
- Install shell does not cache save.
- Support packs isolated.

Vision intact. No drift.
