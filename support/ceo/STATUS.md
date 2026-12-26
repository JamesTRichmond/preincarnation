# PREINCARNATION: CEO Status

_Updated 2026-12-26. Main tip `2f478965` (STATUS rewrite 2026-11-24 after #145). No commits since. Vision intact. Density unmounted._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Support packs isolated. |
| Density path | Not mounted. See ops/DENSITY.md. James-human decision. |
| Open PRs | 7 draft pure-docs STATUS expands (#146–#152). All against current tip. Recommend close duplicates; mark freshest ready after CI. |
| Open issues | #142 (bot-ready: package.json duplicate `test` keys — last wins, quarry tests dead). #71 (bot-ready: rebase remaining support packs). Many james-human (#65–#70, #133 kitchen, #138 live touches). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel/audio polish (#80 hitstop, #135 strike voices, #136 ground step, #137 coat/glass/stone) is on main and vision-aligned.

## QQ-VGEF Gap Matrix (2026-12-26)

**Estimated current band: 86–90% (~87% weighted).** Stable since mid-November. No vision drift.

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core (gameplay feel, progression, narrative pacing, core loop) | 50% | ~90% | Strong: marble tell, skill cap, exact 14 winters, optional kitchen (mood not hunger), hitstop/buffer, ground step, strike voices, county voices second line. Gaps: formal feel/latency harness still missing; pacing of long walks and death chapters not instrumented. |
| Secondary (UI, accessibility, polish, audio coherence) | 20% | ~75% | Comfort settings (#111/#130) live. Gaps: formal a11y checklist incomplete; audio beds/voices coherent but no ledger of all cues; no reduced-motion audit beyond existing. |
| Structural Integrity (tech debt, tests, robustness, CI) | 20% | ~91% | Tests green on main (game glob). SAVE_VERSION 9 stable. Gaps: #142 package.json six duplicate `test` keys (last wins; quarry-creek .js never runs under default `npm test`); no automated latency/feel probe; browser-smoke not gated on every PR. |
| Innovation (reincarnation + sole Marble Vein) | 10% | ~88% | Excellent: one person, death is chapter, sole plot enforced in theme.ts + tests. Density path unmounted (correct). Gaps: none material; innovation is the constraint itself. |

**Weighted estimate: ~87%.** To reach 95%+: close #142, land feel/latency harness, complete a11y checklist, audio coherence ledger, and clear james-human density/kitchen calls.

## Prioritized next actions

1. **Bot-ready:** Collapse package.json `test` duplicates (#142). Preserve all coverage; make quarry-creek tests run under the correct script. Verify `npm test` and `npm run test:game`.
2. **Bot-ready:** Formal feel/latency probe harness (playtest script measuring input-to-frame, hitstop duration, step cadence). No live engine change required.
3. **Bot-ready:** a11y checklist + audit (pictureScale, reduced motion, keyboard, contrast, screen-reader notes). Isolated or docs + tests.
4. **Bot-ready:** Audio coherence ledger (all beds, steps, hits, talk notes). Document frequencies and conditions; no new sounds without approval.
5. **James-human:** Density call (ops/DENSITY.md). Kitchen keep/gate (#133). Confirm #134–#137 live touches (#138).
6. **Process:** Close or rebase draft STATUS PRs #146–#152. Merge one expanded STATUS after this audit. Close #71 as outdated once packs are confirmed merged or archived.

## Open work

Player-facing pulls that still conflict with main are not in this tip. Status-only pulls do not change the walk.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.

_QQ-VGEF audit 2026-12-26. Vision Checklist: PASS. No second plot. No engine/save touch in this update._
