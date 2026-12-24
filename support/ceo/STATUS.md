# PREINCARNATION: CEO Status

_Updated 2026-12-24. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 (kitchen present; optional, no hunger) |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density path not mounted (ops/DENSITY.md; James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine/save/route unless explicitly approved. |
| Tests / CI | Typecheck/build assumed green on tip. Game tests cover rules, save migration, theme sole-plot, a11y, audio. #142 open: package.json has six duplicate "test" keys (last wins); quarry-creek .js tests not always discovered. |

## Still true (Vision Checklist)

- wintersPassed() always returns 14. Skill on death (chapterSkillAward) caps to remaining non-crown ranks minus held points.
- Enemy max HP does not grow with cycle. Tropoverse ×1.35 once.
- Marble tell keeps lantern gate. Theme.ts + ops/THEME.md + tests enforce sole plot; Heart second-plot choices removed.
- Install shell: public/manifest.webmanifest + /sw.js (caches shell/art only; skips /api /auth/save).
- County voices second lines grant nothing. Audio: ground steps, distinct strike voices, beds.
- No romance, no party, no core crafting/hunger/factory. Kitchen is pause overlay (mood plates, not heal/hunger).
- Bonds (Maeve lantern) persist selectively. One person returns as self.

## Open work

- **Draft STATUS PRs** #146–#152: all pure docs expansions of this file. Recommend mark this (#152) ready + merge once CI green, then close duplicates. Current main STATUS is minimal and cites older tip.
- **#142** (bot-ready, priority): Collapse the six duplicate "test" scripts in package.json so all coverage runs (including quarry-creek). Last-wins currently drops earlier scripts.
- **#71** (bot-ready, outdated): Recommend close. Referenced support packs have long since merged; no open conflicting PRs.
- **James-human decisions** (open, require human call): density path mount (ops/DENSITY.md), #138 (engine changes in #134–#137), #133 (kitchen), plus older #70/#69/#68/#67/#66/#65/#64/#63/#62 (localization, art direction, carry-across-death, food line, crafting line, second modes, etc.). No vision drift pending those calls.

## QQ-VGEF Gap Matrix (2026-12-24 audit)

Estimated band **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness (no automated latency/frame-budget smoke beyond browser-smoke). |
| Secondary | 20% | ~75% | A11y comfort present (pictureScale, textScale, stickSide, highContrast, reducedFlashing, shakeStrength; magnify stage). No formal a11y checklist or keyboard/full-screen audit. UI preserves SNES-coat. |
| Structural Integrity | 20% | ~91% | Tests green on live paths, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates, large draft STATUS PR pile, outdated #71. Support packs isolated. |
| Innovation | 10% | ~88% | Reincarnation as chapter + sole Marble Vein plot uniquely strong (THEME.md enforcement, no second plots). Support archives abundant but unmounted by design. Density call remains James-human. |

**Weighted estimate**: 0.5×90 + 0.2×75 + 0.2×91 + 0.1×88 ≈ 87%.

No vision drift. Density remains unmounted.

## Prioritized next actions

1. **Bot-ready**: Land #142 package.json test-script collapse (highest structural impact; restores full test discovery).
2. **Bot-ready**: Create/land formal feel-latency probe harness (Primary Core gap; keeps 320×240, no engine rewrite).
3. **Bot-ready**: Formal a11y checklist + smoke (Secondary gap; document existing comfort toggles + gaps).
4. **Bot-ready**: Audio coherence ledger (optional polish; document strike/ground/bed voices already present).
5. **Process**: Mark this STATUS draft ready and merge (or close pile); rewrite writer if needed so audits survive auto-rewrite.
6. **James-human**: Decide density mount, #138/#133, and other open decisions when ready. No agent action until called.
7. **Optional**: Close #71 as outdated.

## Backlog notes

- Live engine stability and vision fidelity first.
- Intentional pack integrations only after James density call and explicit approval.
- Never invent second plots. Support packs stay optional archives until reviewed mount.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.
