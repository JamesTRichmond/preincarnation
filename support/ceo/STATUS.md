# PREINCARNATION: CEO Status

_Updated 2026-12-29. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (stable since 2026-11-24 STATUS rewrite post-#145)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `npm run test` resolves to `test:game` (last duplicate key wins). #142 open to collapse duplicates. |
| CI / Structure | Stable. Support packs isolated. No vision drift. |

## QQ-VGEF Gap Matrix (2026-12-29)

Estimated band: **86-90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Walk / die / return / Marble Vein sole plot solid. Feel polish (hitstop, ground step, tells) landed. Narrative pacing and onboarding thin. |
| Secondary | 20% | ~75% | A11y comfort present (#130). Formal checklist and latency probe missing. Audio beds + per-stride step exist; coherence ledger open. UI chrome clean. |
| Structural Integrity | 20% | ~91% | Tests green on last runs. #142 package.json duplicate `test` keys (last wins; quarry-creek .js never runs). Density unmounted by design. |
| Innovation | 10% | ~88% | Reincarnation as chapter + Marble Vein as only plot is distinctive and enforced. No second plot risk. |

**Weighted estimate: ~87%.** Path to 95%+ is polish (feel probe, a11y formal, audio ledger) + #142 cleanup + James density / decision calls. No vision breaks required.

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from #86/#104/#107/#109/#15/#116/#117/#127/#130–#137 remain vision-aligned and approved.

## Open work

### Draft STATUS PRs (pure docs, no live impact)
- #146–#152: all expand STATUS beyond the minimal template. Recommend mark freshest ready + merge once CI green, or close duplicates. Base is current tip.

### Bot-ready
- #142: Collapse six duplicate `"test"` scripts in package.json so all coverage runs (priority 1).

### James-human (decisions only)
- Density path (ops/DENSITY.md) — not mounted.
- #138: keep/gate/revert live engine changes from #134–#137.
- #133: kitchen now live (SAVE_VERSION 9).
- Older design calls (#70, #69, #68, #67, #66, #65, #64, #63, #62).

### Outdated
- #71: support-pack PRs listed have long since merged. Recommend close.

## Prioritized next actions

1. Close or merge the draft STATUS PRs (#146–#152) so the living matrix is on main.
2. Land #142 (package.json test script collapse). Vision-compliant pure hygiene.
3. Bot-ready: formal feel/latency probe harness (hitstop, step audio, camera, reduced-motion).
4. Bot-ready: a11y checklist + audit against #130 comfort settings.
5. Bot-ready: audio coherence ledger (beds, steps, hits, talk).
6. James decisions on density and residual engine items when ready.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. The expansion above is the living matrix until the next auto-rewrite.
