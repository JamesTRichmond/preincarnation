# PREINCARNATION: CEO Status

_Updated 2026-12-06. Main tip at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. localStorage. No accounts. Density unmounted (ops/DENSITY.md; James call). Support packs isolated. No vision drift. |
| Live touches | Intentional and previously approved (#86 marble tell, #104 place, #107 HP non-scaling, #109 kitchen/SAVE_VERSION 9, #15 kit-compare, #116 PWA shell, #117 theme map, #127 spectrum fold, #130 comfort/a11y/audio, #131 bag/grave/magnify/satchel, #132 title gate, #134 county voices, #135 strike voices, #136 ground step, #137 coat/glass/stone). No new engine/save touches. |
| Tests | test:game covers src/**/*.test.ts + support/**/*.test.ts; package.json has six duplicate "test" keys (#142 open; last wins, quarry tests dead). |

## QQ-VGEF (estimated 2026-12-06)

Band 86-90%. Primary Core ~90% (feel/progression/tell solid). Secondary ~75% (a11y comfort partial; formal checklist open). Structural ~91% (tests green when run correctly; CI stable on main). Innovation ~88% (sole-plot strong; density unmounted). Gaps: #142 package duplicates, formal feel/latency probe harness, a11y checklist, audio coherence ledger, James density/#138/#133 decisions.

## Open work

- Open PRs: all draft pure-docs STATUS expands (#146–#151). Vision-aligned. Blockers: draft + CI unstable/pending. Recommend mark #151 ready + merge once green, or close duplicates.
- Issues: #142 bot-ready (collapse package.json test keys; preserve coverage). #71 outdated (PRs merged). James-human: #138/#133/#70 etc. density call, art/audio/localization decisions.
- Backlog: bot-ready issues for feel/latency probe, a11y checklist, audio coherence (forms pending). No live engine.ts/save.ts without explicit approval.

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Narrative Bible remains optional; no second plot.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Expanded matrix here for nightlies until next rewrite.
