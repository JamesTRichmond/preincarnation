# PREINCARNATION: CEO Status

_Updated 2026-12-10. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no live commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 (types.ts / save.ts) |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md; James call). |
| Tests | package.json has six duplicate "test" keys (#142); last wins so quarry-creek .js never runs. test:game covers src/** and support/**. |
| CI / PRs | No open non-draft PRs. Draft STATUS expands #146–#152. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from #86/#104/#107/#109/#15/#116/#117/#127/#130–#137 remain vision-aligned under explicit merges.

## QQ-VGEF Gap Matrix (2026-12-10)

Estimated band: **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core (gameplay feel, narrative pacing, core loop) | 50% | ~90% | Walk/die/return solid. Marble Vein sole plot enforced. Feel polish (#80/#135–#137) landed but no quantitative latency/hitstop/stride harness. Narrative pacing good; no second plot. |
| Secondary (UI/accessibility, audio, polish) | 20% | ~75% | Comfort settings (#130) live. Distinct strike/ground audio landed. Missing formal a11y checklist and audio coherence ledger. |
| Structural Integrity (tests, tech debt, CI) | 20% | ~91% | Tests green on test:game. #142 package.json duplicates (priority). Draft STATUS PRs only. No Sev1/2. |
| Innovation (reincarnation + Marble Vein) | 10% | ~88% | Strong sole-plot constraint, 14-winter exact, selective bonds. Density call and some james-human decisions remain open. |

### Prioritized next actions

1. Close or mark ready + merge freshest draft STATUS PR (#152); close #146–#151 as duplicates. Close #71 as outdated.
2. Bot-ready: #142 package.json collapse (preserve all coverage; last-wins currently drops quarry tests).
3. Bot-ready: feel/latency probe harness (forms presented; submit to create).
4. Bot-ready: formal a11y checklist + comfort audit.
5. Bot-ready: audio coherence ledger.
6. James-human: density mount call (ops/DENSITY.md), #138/#133 engine/kitchen decisions, other #62–#70.

## Open work

- #142 (bot-ready, package.json)
- #71 (outdated; recommend close)
- james-human decisions: #138, #133, #70, #69, #68, #67, #66, #65, #64, #63, #62
- Draft STATUS: #146–#152

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge. Manual expansion here for audit completeness. Vision intact. No drift.
