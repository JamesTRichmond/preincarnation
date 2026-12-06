# PREINCARNATION: CEO Status

_Updated 2026-12-06. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite 2026-11-24 after #145). No commits since._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `test:game` green (globs cover live + support). Duplicate `test` keys in package.json (last wins); #142 open. |
| Open PRs | Draft pure-docs STATUS expands #146–#151 only. No live-engine open PRs. |
| Open issues | #142 (bot-ready package.json collapse), #71 (outdated support-pack rebase), james-human decisions #62/#63/#65/#66/#67/#68/#69/#70/#133/#138 and density. |

## QQ-VGEF Progress Audit (2026-12-06)

Estimated band: **86–90%**.

| Pillar | Weight | Estimate | Notes / Gaps |
|---|---|---|---|
| Primary Core (gameplay feel, narrative pacing, core loop) | 50% | ~90% | Hitstop, marble tell, place-underfoot, coat/glass/stone, steps, strike voices, optional kitchen landed. Gaps: formal feel/latency probe harness, measured input-to-draw, narrative pacing density call. |
| Secondary (UI / accessibility / comfort) | 20% | ~75% | Comfort settings (#111/#130) live. Gaps: formal a11y checklist, keyboard/reduced-motion verification script. |
| Structural Integrity (tech debt, tests, stability) | 20% | ~91% | Main stable, tests green, no Sev1/2. Gaps: package.json six duplicate `test` keys (#142), quarry-creek .js not in globs, many draft STATUS PRs, #71 stale. |
| Innovation (reincarnation + sole Marble Vein) | 10% | ~88% | Sole-plot enforcement strong (#127 and later). Theme map, no second plot. Gaps: none critical; density remains james-human. |

**Overall ~86–90%.** Vision Checklist fully satisfied on main. No drift.

## Prioritized next actions

1. **Bot-ready:** Collapse package.json test keys and include quarry-creek tests (#142). Highest structural impact, zero live risk.
2. **Bot-ready:** Feel/latency probe harness (forms presented). Lifts Primary Core measurement.
3. **Bot-ready:** Formal a11y checklist + smoke assertions (forms presented). Lifts Secondary.
4. **Bot-ready:** Audio coherence ledger (forms presented). Documents live mixer.
5. **James-human:** Density call (ops/DENSITY.md), kitchen keep/gate (#133), live engine changes from #134–#137 (#138), art/audio direction (#65), crafting line (#62), what carries on death (#66).
6. **Process:** Mark freshest STATUS expand ready or close duplicates #146–#151. Recommend close #71 as outdated.

## Path to 95%+

- Land the three new bot-ready polish issues + #142 (structural + measured feel + a11y + audio docs).
- James decisions on density and the open james-human items that affect live scope.
- Formal re-score after the probes exist.
- No new plot, no party, no crafting core, no hunger, 14 winters exact, 320×240 preserved.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merges. Expansion lives here until the next rewrite.
