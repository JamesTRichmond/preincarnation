# PREINCARNATION: CEO Status

_Updated 2026-12-11. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). No commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 (src/game/types.ts) |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 Canvas. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md — James call). |
| Tests | `npm test` = `npm run test:game` (last `test` key wins). Green on main. package.json has 6 duplicate `"test"` keys (#142). Quarry-creek `.js` tests not in glob. |
| CI / Structure | Stable. Support packs isolated. No open feature PRs. |

## QQ-VGEF Gap Matrix (2026-12-11)

Estimated band: **86–90%** (weighted ~87%).

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core | 50% | ~90% | Feel solid (hitstop, ground step, strike voices, county second lines). Narrative pacing strong around sole plot and 14-winter chapters. Gaps: formal feel/latency probe harness, longer play sessions for pacing confirmation. |
| Secondary | 20% | ~75% | Comfort/a11y settings exist (pictureScale etc. from earlier). Kitchen live (pause-only, #109). Gaps: formal a11y checklist, audio coherence ledger, UI polish for reduced-motion / high-contrast edge cases. |
| Structural Integrity | 20% | ~91% | Tests green, typecheck/build clean, SAVE_VERSION 9 stable, migrations respected. Gaps: #142 package.json duplicates (tech debt, conflicts on future PRs), #71 outdated. |
| Innovation | 10% | ~88% | Reincarnation + Marble Vein sole plot is the distinctive core. Theme map (#117) and dissonance note (#127) reinforce it. Gaps: density call (James), any further optional agency without second plot. |

**Overall:** Healthy, vision-intact, no drift. Highest-impact remaining work is tooling cleanup + formal polish probes that do not touch the live engine without approval.

## Open work

- **Draft STATUS expands:** #146–#152 (all pure docs, draft, based on current main). Recommend close as superseded by this update or mark one ready after CI.
- **Bot-ready:** #142 (package.json collapse — priority 1). #71 (outdated — recommend close or update).
- **James-human:** #138 (ratify or modify #134–#137 engine audio/feel), #133 (kitchen keep/modify/remove), density mount (ops/DENSITY.md), #70/#66 etc. (many superseded by later rulings).

## Prioritized next actions

1. Merge or close the draft STATUS PRs; land this audit.
2. Bot: resolve #142 (one `test` key, include quarry-creek `.js` in glob, preserve coverage).
3. Bot: add feel/latency probe harness (isolated, no engine change).
4. Bot: formal a11y checklist + audio coherence ledger (docs + optional isolated tests).
5. James: density call, #138 ratification, #133 kitchen decision.

Vision checklist holds. No second plot. Death remains a chapter. The job continues.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Manual expansion is intentional for audits.
