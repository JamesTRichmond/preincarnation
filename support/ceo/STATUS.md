# PREINCARNATION: CEO Status

_Updated 2026-12-30. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `test:game` green on last verified tip; package.json has duplicate `test` keys (#142). |
| Support packs | Isolated; no live engine/save/route mounts pending density call. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Theme map enforces sole plot; no second plots introduced.

## Open work

- Draft STATUS expansion PRs #146–#152 (pure docs; recommend mark freshest ready + merge once CI green, close duplicates).
- #142 (bot-ready): collapse six duplicate `"test"` keys in package.json; ensure quarry-creek `.js` tests run.
- #71 (outdated; recommend close as superseded by merged packs).
- James-human: density mounting (ops/DENSITY.md), #138 (ratify or revert #134–#137 engine touches), #133 (kitchen keep/gate/remove), others (#70 winter variance, #67/#66 pacing/keepsakes).

## QQ-VGEF Gap Matrix (2026-12-30)

Estimated band **86-90%** (~87% weighted). Vision intact; no drift.

| Pillar | Weight | Estimate | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Feel strong (per-stride steps, per-enemy hit notes, tell lengths, skill cap, kitchen pause-only, no cycle HP scaling). Narrative pacing holds sole Marble Vein. Gaps: formal feel/latency probe harness, minor polish on first-life line and particle caps. |
| Secondary | 20% | ~75% | Comfort/a11y settings live (#130 magnify, reduced motion). Audio beds + wobble present. Gaps: formal a11y checklist, audio coherence ledger, picture-scale edge cases. |
| Structural Integrity | 20% | ~91% | Tests green on verified tips, typecheck/build clean historically, no Sev1/2, support packs isolated, SAVE_VERSION 9 stable, bifrost pointer clean. Gaps: #142 package.json duplicates (last key wins; quarry tests dead), STATUS auto-rewrite minimal. |
| Innovation | 10% | ~88% | Reincarnation as chapter (exactly 14 winters, return as self, selective bonds like Maeve’s lantern) + sole Marble Vein plot strongly enforced (theme.ts, no Heart second-plot choices). Gaps: density call (unmounted by design), optional agency depth without second plot. |

**To 95%+**: Land #142, formal feel/latency + a11y + audio ledgers (bot-ready), James decisions on density/#138/#133, then targeted polish that never mounts a second plot or essential gate.

## Prioritized next actions

1. Bot: Close or mark ready the STATUS draft cluster (#146–#152); prefer one clean expansion.
2. Bot: #142 package.json collapse (preserve all coverage including quarry `.js`).
3. Bot: Feel/latency probe harness (isolated, no engine touch).
4. Bot: A11y checklist + audio coherence ledger (docs + optional isolated tests).
5. James: Density, #138 ratification, #133 kitchen decision.
6. Then: Intentional live polish only with explicit approval; support packs stay optional archives.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge. Pure docs; no live impact.
