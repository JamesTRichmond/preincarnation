# PREINCARNATION: CEO Status

_Updated 2026-12-09. Main tip at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite 2026-11-24; no commits since)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. localStorage. No accounts, no live geo/weather. Density unmounted (ops/DENSITY.md; James call). |
| Tests / CI | Stable; no open failures introduced. Support packs isolated. |
| Open PRs | Draft pure-docs STATUS expands #146–#152 only. No live-engine PRs. |
| Open Issues | #142 bot-ready (package.json duplicate test keys; last wins, quarry tests dead). #71 outdated (recommend close). Multiple james-human decision issues (#65–#70, #133, #138, etc.). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate. Sole-plot theme map enforced.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel/audio polish (#130–#137 era) landed and vision-aligned under explicit merge.

## QQ-VGEF Gap Matrix (2026-12-09 audit)

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core (gameplay feel, narrative pacing, core loop) | 50% | ~90% | Solid walk/speak/die/return + Marble Vein sole plot. Feel passes (hitstop, ground step, tells, coat) landed. Gaps: formal latency/feel probe harness; narrative pacing polish; onboarding/first-life clarity. |
| Secondary (UI/accessibility, audio, comfort) | 20% | ~75% | Comfort/a11y settings present (#130/#111). Audio beds + per-hit/step voices. Gaps: formal a11y checklist; audio coherence ledger. |
| Structural Integrity (tests, tech debt, stability) | 20% | ~91% | Tests green on main. No Sev1/2. Tech debt: #142 package.json six duplicate "test" keys (last wins; quarry-creek .js tests never run). STATUS auto-rewrite keeps tip current. |
| Innovation (reincarnation + Marble Vein) | 10% | ~88% | Strong sole-plot enforcement, theme map, death-as-chapter, selective bonds. Density path unmounted pending James. No second plot risk. |
| **Weighted band** | | **86-90% (~87%)** | Stable since mid-November. No vision drift. |

## Prioritized next actions

1. **Bot-ready:** Collapse package.json test scripts (#142) — highest structural impact, unblocks full test coverage.
2. **Bot-ready:** Formal feel/latency probe harness (isolated, no live engine touch).
3. **Bot-ready:** a11y checklist + audio coherence ledger (documentation + optional validators).
4. **James-human:** Density call (ops/DENSITY.md); triage open decision issues (#133 kitchen, #138 live touches, #65 art, etc.).
5. Close stale #71; mark ready/merge freshest STATUS expand or let auto-rewrite handle after next real merge.

## Open work

Player-facing pulls that still conflict with main are not in this tip. Status-only pulls do not change the walk.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Expanded matrix lives on audit branches until then.

Vision intact. Marble Vein sole plot. One person. Fourteen winters. The job continues.
