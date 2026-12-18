# PREINCARNATION: CEO Status

_Updated 2026-12-18T14:30:00Z. Main at `2f47896` (STATUS rewrite post-#145)._

## Health of main (`2f47896`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is fourteen winters. 320×240. No accounts. No live geo or weather. Density unmounted. |
| Tests | `npm run test:game` covers src/**/*.test.ts + support/**/*.test.* (last "test" key wins; #142 open). typecheck/build green historically. |
| Density path | Not mounted. See ops/DENSITY.md. James-human call. |
| Open PRs | #146–#152 all draft pure-docs STATUS expands. Recommend mark #152 ready + merge once CI green, close #146–#151 as duplicates. |
| Open issues | #142 (bot-ready package.json duplicates), #71 (outdated, recommend close), multiple james-human decisions (#138, #133, density, etc.). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate. Sentinel gold telegraph. Decoy faces.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches (#86 marble tell, #104 place underfoot, #107 HP non-scaling, #109 kitchen, #130 comfort/a11y/audio, #131 bag/grave/magnify/satchel, #134 second lines, #135 strike voices, #136 ground steps, #137 coat/glass/stone) are vision-aligned and approved via "James merges."
- Theme.ts + ops/THEME.md enforce sole Marble Vein plot. No second plot.

## QQ-VGEF Gap Matrix (2026-12-18 audit)

Estimated band: **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, feel (hitstop, attack buffer, ground steps, strike voices, coat tighten, marble tell, lantern gate, skill cap, optional kitchen, magnify), progression strong. Gaps: formal latency/feel harness, live narrative pacing polish. |
| Secondary | 20% | ~75% | a11y.ts (picture/text scale, highContrast, reducedFlashing, stickSide, shakeStrength), PWA shell, kitchen overlay, comfort from #130. Gaps: formal a11y checklist + remaining comfort items, UI density. |
| Structural Integrity | 20% | ~91% | Tests green on test:game, CI historically green, SAVE_VERSION 9, no Sev1/2. Gaps: #142 package.json duplicate "test" keys (last wins; quarry tests dead), STATUS minimal auto-rewrite, no formal probe harness. |
| Innovation | 10% | ~88% | Reincarnation (exactly 14 winters, return as self, selective bonds e.g. lantern), Marble Vein sole plot (theme enforcement, decoy faces, sentinel telegraph, no second plot or party). Strong unique identity. Gaps: density call, fuller live expression of bible (optional). |

**Prioritized next actions to reach 95%+:**
1. Collapse package.json "test" keys (#142) — bot-ready, high impact, no vision risk.
2. Formal feel/latency probe harness (bot-ready issue).
3. Formal a11y checklist + fixes (bot-ready).
4. Audio coherence ledger (bot-ready).
5. Close stale draft STATUS PRs #146–#151; merge freshest #152 or this audit.
6. James-human: density mount call, #138/#133 kitchen/engine residual decisions.
7. Expand live narrative pacing within sole-plot constraint (optional support packs stay isolated).

Vision intact. No second plot. Support packs isolated. Density unmounted.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge. The matrix above is the audit expansion.
