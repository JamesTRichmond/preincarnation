# PREINCARNATION: CEO Status

_Updated 2026-12-03. Main tip at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md; James call). Support packs isolated. |
| Tests | `test:game` green on last verified tip; #142 package.json duplicate `test` keys mean last wins (`npm test` = `test:game`). Quarry-creek `.js` tests not auto-run. |
| Open PRs | Draft pure-docs STATUS expands #146–#150. No player-facing open PRs. |
| Open issues | #142 (bot-ready package cleanup, priority), #71 (outdated, recommend close), multiple #james-human decisions (#138, #133, density, etc.). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate. Sole-plot theme map and fold line live.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from approved merges (#86 tell, #104 place, #107 HP, #109 kitchen, #15 bag, #116 PWA, #117 theme, #127 fold, #130–#137 feel/audio) remain vision-aligned.

## QQ-VGEF Progress Audit (2026-12-03)

Estimated band: **86–90%** (stable; no live drift since Nov 11 tip advance).

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core (gameplay feel, narrative pacing, core loop) | 50% | ~90% | Walk/die/return solid. Marble Vein sole plot enforced. Feel polish landed (hitstop, ground step, strike voices, coat/glass/stone). Gaps: formal latency/feel harness, narrative pacing probes (county voice density, first-life line length), optional agency polish without second plot. |
| Secondary (UI/accessibility, comfort) | 20% | ~75% | Magnify, comfort flags, reduced motion live. Gaps: formal a11y checklist (contrast, keyboard, screen-reader notes, scale limits), audio coherence ledger, title/pause polish edge cases. |
| Structural Integrity (tech debt, tests, stability) | 20% | ~91% | Tests green when run correctly. Vision checklist holds. Gaps: #142 package.json six duplicate `test` keys (last wins; quarry tests dead), STATUS auto-rewrite produces minimal file (expansion PRs draft), outdated #71. |
| Innovation (reincarnation + Marble Vein) | 10% | ~88% | Strong unique identity. Theme map, fold line, no second plot. Gaps: density call (James), selective bond persistence decisions, optional pack integration without mounting second systems. |

**Overall:** Primary strong; secondary and structural polish remaining for vanguard. No vision drift. Density remains James-human.

## Prioritized next actions

1. **Bot-ready:** Collapse package.json `test` duplicates (#142). Highest structural impact, zero live risk.
2. **Bot-ready:** Formal feel/latency probe harness (isolated, no engine touch until approved). Document current frame timing, hitstop, step audio.
3. **Bot-ready:** A11y checklist + comfort audit (settings, contrast, reduced motion, scale). Produce report under support/ceo/.
4. **Bot-ready:** Audio coherence ledger (beds, steps, hits, talk notes). Document current mixer; flag dissonance.
5. Close or update #71 (outdated; referenced PRs merged).
6. **James-human:** Density path call (ops/DENSITY.md). Kitchen keep/gate (#133). Engine approval retrospective (#138). Other authenticity/design rulings as bandwidth allows.
7. Merge freshest STATUS expand once CI green, or this audit PR; let auto-rewrite settle tip.

## Open work

Draft STATUS PRs #146–#150 are pure docs and vision-aligned; recommend mark ready + merge the freshest after CI, or close duplicates after this lands. No player-facing open PRs. Support packs remain unmounted until density.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Expansions like this one provide the durable matrix until the next rewrite.
