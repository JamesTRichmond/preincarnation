# PREINCARNATION: CEO Status

_Updated 2026-12-01. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `npm run test` last-wins to `test:game` (see #142). Typecheck/build expected green. Support packs isolated. |
| Live touches | Intentional and previously approved: marble tell (#86), placeUnderfoot (#104), HP non-scaling (#107), kitchen optional (#109), bag/grave/magnify/satchel (#131), title gate (#132), county voices (#134), strike voices (#135), ground step (#136), coat/glass/stone (#137), theme map (#117), PWA shell (#116), bifrost pointer (#144). No second plot. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate. Sentinel gold telegraph preserved.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call (ops/DENSITY.md).
- Kitchen is live but optional; plates mood not heal; no hunger.
- One person. No party. No romance. No crafting economy as core.

## QQ-VGEF Progress Audit (2026-12-01)

Estimated band: **86-90%** overall. Stable since post-#59. No vision drift.

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core (gameplay feel, narrative pacing, core loop, Marble Vein tell) | 50% | ~90% | Strong sole-plot enforcement, 14-winter exact, skill cap, marble tell, ground step, strike voices, county voices. Gaps: formal feel/latency probe harness, longer pacing validation for reincarnation chapters, optional density mount decision. |
| Secondary (UI/accessibility, comfort, a11y, polish) | 20% | ~75% | Magnify stage scroll, high-contrast/reduced-motion settings present. Gaps: formal a11y checklist and audit, full keyboard/screen-reader coverage verification, comfort edge cases. |
| Structural Integrity (tech debt, tests, stability, CI) | 20% | ~91% | Tests green on main path, SAVE_VERSION 9 migration solid, no Sev1/2. Gaps: #142 package.json duplicate `test` keys (last wins; quarry-creek .js never runs under default), formal latency harness, STATUS auto-rewrite is minimal. |
| Innovation (reincarnation + Marble Vein unique feel) | 10% | ~88% | Strong: sole plot, death as chapter, selective bonds (lantern), SNES-coat Vermont tone, no second games. Gaps: James density call, optional agency depth without new systems. |

**Overall:** 86-90%. Path to 95%+ is polish and decision closure, not new systems.

## Open work

### Draft PRs (pure docs, vision-aligned)
- #148 [WIP] Update STATUS.md for 2026-11-30 progress audit (freshest; recommend mark ready + merge on CI green)
- #147 [WIP] Update CEO status with full nightly matrix for 2026-11-29
- #146 [WIP] Update STATUS.md to expand beyond minimal header

Recommend: merge #148 (or this branch) once green; close duplicates.

### Bot-ready
- #142: Collapse the six duplicate "test" scripts in package.json; quarry-creek .js tests never run. **Priority 1.**
- #71: Outdated (support packs largely merged). Recommend close.

### James-human (decisions only)
- Density path mount (ops/DENSITY.md) — only if keeps sole plot, no core system, no save change.
- #138: Keep/gate/revert live engine changes from #134–#137.
- #133: Keep/gate/remove county kitchen (SAVE_VERSION 9).
- Others (#70, #69, #68, #67, #66, #65, #64, #63, #62) remain open for authenticity, art, carry, etc.

## Prioritized next actions

1. Resolve #142 (package.json test collapse) — bot-ready, high structural impact.
2. Create/land formal feel/latency probe harness (bot-ready issue).
3. Formal a11y checklist + fixes (bot-ready).
4. Audio coherence ledger (bot-ready).
5. James: density call + kitchen/#138 decisions.
6. Merge STATUS expand (this or #148) to stop minimal auto-rewrite lag.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Prefer full matrix until the script is expanded.
