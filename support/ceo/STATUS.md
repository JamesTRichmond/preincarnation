# PREINCARNATION: CEO Status

_Updated 2026-12-25. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md james-human). Support packs isolated. |
| Tests | `npm run test` resolves to last key (`test:game`). Typecheck/build expected green. Known: six duplicate `test` keys in package.json (#142). |
| CI / Automations | Nightly CEO and QQ-VGEF triggers active. No open non-draft PRs for code. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel, audio, county voices, kitchen (optional), magnify, satchel desk, and theme map are vision-aligned.

## QQ-VGEF Progress Audit (2026-12-25)

Estimated band: **86-90%** (weighted ~87%).

| Pillar | Weight | Estimate | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop solid: wake on Middlebury Green, Maeve first, shovel by stone, east; 14 winters exact; Marble Vein sole plot (theme.ts enforces). Feel passes (#80, #136-#137), audio beds + per-stride + hit voices, county second lines, kitchen from pause only. Gaps: formal latency/feel harness not yet instrumented; narrative pacing of county voices and first-life line could use playtest tightening. |
| Secondary | 20% | ~75% | a11y comfort settings live (pictureScale, reduced motion/flash, high contrast, stick side). Magnify without door mark. Gaps: formal a11y checklist and browser smoke matrix not locked; UI chrome localization undecided (#69). |
| Structural Integrity | 20% | ~91% | Tests green on last run claims; SAVE_VERSION 9 migration stable; no Sev1/2. Gaps: package.json six duplicate `test` keys (last wins; quarry-creek .js never runs via npm test) — #142 open bot-ready. Draft STATUS PRs #146–#152 pile up. |
| Innovation | 10% | ~88% | Reincarnation as chapter + Marble Vein sole plot strongly reinforced (theme map, dissonance notes, no second plot). Support packs dense and isolated. Gaps: density mount call still james-human; some james-human decisions (#138, #133, #65 etc.) open. |

**Weighted estimate:** 0.50×90 + 0.20×75 + 0.20×91 + 0.10×88 ≈ 87%.

No vision drift. Density remains unmounted by design.

## Open work

### Draft PRs (all pure docs STATUS expands; vision-aligned; held: draft + CI unstable/pending)
- #152 (Dec 7 QQ-VGEF), #151, #150, #149, #148, #147, #146. Recommend mark freshest ready + merge once CI green, or close duplicates. This audit supersedes prior matrices.

### Issues
- **bot-ready #142**: Collapse the six duplicate "test" scripts in package.json; ensure quarry-creek coverage preserved in test:game or explicit script.
- **bot-ready #71**: Outdated (support packs largely merged). Recommend close.
- **james-human**: #138 (engine changes #134–#137), #133 (kitchen), #70 (winters/geo), #69 (localization), #68 (authenticity), #67 (core loop), #66 (what carries), #65 (art/audio), #64 (second modes), #63 (food), #62 (crafting line). Density call (ops/DENSITY.md) is James's.

## Prioritized next actions

1. **Bot-ready**: Resolve #142 (package.json test keys) — highest structural impact, preserves all coverage.
2. **Bot-ready**: Instrument a minimal feel/latency probe harness (frame timing, hitstop, step audio, particle caps) under ops/ or scripts/; no live engine change without approval. Acceptance: runs in CI or smoke, documents baseline.
3. **Bot-ready**: Formal a11y checklist (reduced motion/flash, scale, contrast, keyboard/stick, screen reader notes for title/pause) + browser-smoke matrix update. No new systems.
4. **Bot-ready**: Audio coherence ledger (beds, hit voices, step grounds, talk notes) documenting current mixer and freeze behavior.
5. Close or mark-ready the draft STATUS PRs; prefer one current expansion.
6. **James-human**: Density mount decision; triage #138/#133 and other open decisions when ready.

## To reach 95%+

- Land formal feel/latency harness and a11y checklist (Primary + Secondary gains).
- Clear #142 and draft STATUS pile (Structural).
- James decisions on density and residual engine/kitchen calls (Innovation/Primary confidence).
- Optional: playtest tightening of county second lines and first-life Maeve/shovel/east pacing.

Vision Checklist remains satisfied on main. Support packs stay optional until explicit reviewed integration.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge. Expanditions live until the next auto-rewrite.
