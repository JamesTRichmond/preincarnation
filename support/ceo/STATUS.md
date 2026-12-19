# PREINCARNATION: CEO Status

_Updated 2026-12-19. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `npm run test:game` covers live + support. package.json has six duplicate `test` keys (#142); last wins so some packs are dead. |
| CI / PRs | No open non-draft PRs. Draft STATUS expands #146–#152 remain open. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from #86/#104/#107/#109/#15/#116/#117/#127/#130–#137 remain intentional and vision-aligned under explicit merge.

## QQ-VGEF Gap Matrix (2026-12-19 audit)

Estimated band: **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core (gameplay feel, progression, Marble Vein tell, reincarnation loop) | 50% | ~90% | Feel passes (#80, #135–#137) landed. Marble tell live. 14-winter exact. Skill cap. Gaps: formal latency/feel harness, longer narrative pacing probes. |
| Secondary (UI/a11y, comfort, audio, optional agency) | 20% | ~75% | Comfort/a11y settings exist. Audio beds + per-hit/step voices. Gaps: formal a11y checklist, audio coherence ledger, magnify polish. |
| Structural Integrity (tests, CI, tech debt, save migration) | 20% | ~91% | Tests green on main path. SAVE_VERSION 9 stable. Gaps: #142 package.json duplicate test keys (quarry tests dead), no formal latency harness. |
| Innovation (reincarnation + sole Marble Vein, Vermont coat) | 10% | ~88% | Sole-plot enforcement strong (theme.ts, #127). County voices, kitchen optional. Gaps: James density call, remaining james-human decisions. |

**Overall estimated: 86–90%.** Path to 95%+ is polish (harness + checklist) + #142 cleanup + James decisions, not new plots.

## Open work / prioritized next actions

1. **Bot-ready #142**: Collapse the six duplicate `test` scripts in package.json so all listed coverage runs (preserve every previous test file).
2. **Bot-ready**: Feel/latency probe harness (measure hitstop, step, talk latency; no engine change).
3. **Bot-ready**: a11y checklist (pictureScale, reduced-motion, high-contrast, keyboard) against live 320×240.
4. **Bot-ready**: Audio coherence ledger (beds, hit voices, step grounds, talk notes).
5. Close or mark-ready the draft STATUS PRs #146–#152 (duplicates of this expansion).
6. **James-human**: density mount call (ops/DENSITY.md), #138/#133 engine-approval confirmations, remaining authenticity/vibe decisions (#65–#70).

## Open PRs (all draft, pure docs)

- #146–#152: STATUS expansions. Recommend mark #152 (or this branch) ready + merge once CI green; close the rest as duplicates.

## Issues of note

- #142 (bot-ready, priority 1): package.json test duplicates.
- #71 (outdated; recommend close): support-pack PRs already merged.
- #138, #133, #65–#70, #62–#64 (james-human): design/authenticity calls.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Vision Checklist holds. No second plot.
