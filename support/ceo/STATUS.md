# PREINCARNATION: CEO Status

_2026-12-15 QQ-VGEF progress audit. Main tip: `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite after #145). No commits since 2026-11-24._

## Health of main

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests / CI | Game tests historically green; #142 records that six duplicate `test` keys mean last wins and quarry-creek `.js` tests never run under standard commands. |
| Open PRs | #146–#152 all draft pure-docs STATUS expansions against this tip. No live-engine PRs. |
| Open issues | #142 (bot-ready package cleanup), #71 (outdated, recommend close), multiple james-human (#138/#133 density and others). |

No vision drift. Support packs remain isolated. Auto STATUS rewrite produces minimal template; expanded audits live on draft branches until workflow is adjusted.

## QQ-VGEF Gap Matrix (2026-12-15)

Estimated band: **86–90%** (weighted ~87%). Judgment estimates; gaps unchanged in substance since prior audits.

| Pillar | Weight | Estimate | Strengths | Remaining gaps |
|---|---:|---:|---|---|
| Primary Core | 50% | ~90% | Core loop, exactly 14 winters, skill cap on death, marble tell + lantern gate, hitstop, ground steps, county voices, kitchen optional. | Formal feel/latency probe harness still absent. |
| Secondary | 20% | ~75% | Comfort/a11y settings (#130), magnify stage, reduced-motion. | No formal accessibility checklist or verified keyboard/screen-reader pass. |
| Structural Integrity | 20% | ~91% | Typecheck/build historically pass; no Sev1/2. Vision Checklist enforced. | #142 package.json duplicates (test discovery gap); overlapping draft STATUS PRs; outdated #71. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong (theme.ts, #127). Reincarnation as chapter + Marble Vein distinctive. Abundant optional support packs. | Packs unmounted by design; density call remains James-human. |

## Prioritized next actions

1. **Land #142** — collapse duplicate `test` keys in package.json; ensure quarry-creek `.js` tests are discoverable without touching live engine/save.
2. **Close outdated #71** and mark one STATUS draft ready (or close all and land this audit) once CI green.
3. **Bot-ready polish** (highest impact, vision-compliant):
   - Formal feel/latency probe harness for Primary Core.
   - Accessibility checklist for Secondary.
   - Audio coherence ledger (beds, steps, hits, talk) for feel consistency.
4. James-human decisions (#138 live engine touches, #133 kitchen, density path) remain open; do not mount packs or alter sole-plot constraints without explicit approval.

## Path to 95%+

- Resolve #142 and close stale process debt → Structural ~95%.
- Ship feel/latency probe + a11y checklist → Primary ~95%, Secondary ~85%.
- Audio ledger + James density call (if affirmative and gated) → Innovation and overall band into low-mid 90s.
- Maintain Vision Checklist on every change. No second plots.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Expanded audits require workflow adjustment or live only on branches until then.
