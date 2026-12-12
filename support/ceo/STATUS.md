# PREINCARNATION: CEO Status

_Updated 2026-12-12. Main at `2f478965` (STATUS rewrite post-#145). No commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `test:game` covers live + support; package.json has six duplicate `test` keys (#142). Quarry-creek .js tests never run. |
| Live engine | Intentional touches from #86 (marble tell), #104 (place underfoot), #107 (no cycle HP scale), #109 (kitchen, SAVE_VERSION 9), #15 (kit bag), #116 (PWA shell), #117 (theme map), #127 (spectrum fold), #130–#137 (feel/audio/a11y polish) approved via explicit merges. No second plot. |
| Support packs | Isolated under support/grok-*; none mounted on live walk except approved. |

## QQ-VGEF Gap Matrix (2026-12-12 estimate)

**Overall band: 86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core (gameplay feel, progression, narrative pacing) | 50% | ~90% | Feel polish landed (#135 hit voices, #136 ground step, #137 coat/glass/stone). Skill cap, marble tell, lantern gate, 14 winters exact, no HP cycle scale. Gaps: formal feel/latency probe harness, narrative pacing audit of chapter transitions and county voices. |
| Secondary (UI/accessibility, comfort) | 20% | ~75% | Comfort settings (#111/#130), magnify stage, reduced flashing/shake. Gaps: formal a11y checklist (keyboard, screen reader, high contrast, text scale verification), latency under load. |
| Structural Integrity (tech debt, tests, robustness) | 20% | ~91% | Tests strong (hundreds pass). STATUS auto-rewrite works. Gaps: #142 package.json duplicate test scripts (last wins; quarry tests dead), large artifacts inflate .git, residual open issues on older decisions. |
| Innovation (reincarnation + sole Marble Vein) | 10% | ~88% | Theme map enforces every live verb to the one plot. Spectrum fold named as folded county, not second plot. Heart second-plot choices removed. Gaps: none critical; density mount remains james-human. |

**Vision Checklist: PASS.** No drift. Marble Vein sole plot. One person. Death is a chapter of exactly 14 winters. No party/romance/crafting core. 320×240 preserved. localStorage SAVE_VERSION 9 respected. Support packs isolated.

## Open work

### Draft STATUS PRs (pure docs, vision-aligned)
#146–#152 all expand STATUS beyond the minimal auto-rewrite. #152 is freshest (Dec 7 audit). Recommend mark ready + merge once CI green, or close duplicates after one lands. No live impact.

### Bot-ready
- #142: Collapse six duplicate `test` scripts in package.json so all listed coverage runs (quarry-creek .js currently dead).
- #71: Outdated (PRs #42/#49/#59 etc. already merged); recommend close.

### James-human (decisions only a human can make)
- #138: Review/keep/gate/revert live engine changes from #134–#137.
- #133: Keep/gate/remove county kitchen (SAVE_VERSION 9).
- Density path (ops/DENSITY.md): mount or keep unmounted.
- #70, #62, #65–#69 and others: older design calls (winter variance, crafting line, art direction, localization, etc.).

## Prioritized next actions

1. Resolve #142 (package.json test collapse) — highest structural impact, bot-ready, no engine touch.
2. Create and land bot-ready issues for: feel/latency probe harness, formal a11y checklist, audio coherence ledger. All stay vision-compliant (no new plots, no unapproved engine.ts/save changes).
3. Mark #152 (or freshest STATUS expand) ready and merge after CI green; close #146–#151 as duplicates.
4. James decisions on #138/#133/density to unlock or confirm current live state.
5. Close #71 as outdated.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. The expansion above records the full matrix until the next auto-rewrite.
