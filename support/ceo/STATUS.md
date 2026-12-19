# PREINCARNATION: CEO Status

_Updated 2026-12-18 (nightly). Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Support packs isolated. |
| Density path | Not mounted. See ops/DENSITY.md. That call is James's. |
| Typecheck / build / tests | Green on tip (per prior evidence). No Sev1/2. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Comfort/a11y settings live in preincarnation.a11y.v1 (#130). Ground steps, strike voices, county second lines landed.

## QQ-VGEF estimated band (2026-12-18)

**86–90% (~87% weighted).** Stable since mid-November.

| Pillar | Weight | Estimate | Notes |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | a11y comfort and magnify present. Gap: formal checklist and audit ledger. |
| Structural Integrity | 20% | ~91% | Tests green, typecheck/build pass. Tech debt: #142 package.json duplicate test keys (last wins; quarry .js not always discovered), many draft STATUS PRs. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong. Reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted. |

Gaps unchanged in substance. No vision drift.

## Open work

- **Draft STATUS PRs #146–#152** (all pure docs expansions of this file). Recommend mark #152 ready + merge once CI green, then close #146–#151 as duplicates. Auto-rewrite will produce a minimal template after merge; this expanded matrix is the living record until then.
- **#142** (bot-ready): Collapse six duplicate `"test"` scripts in package.json so all intended coverage (including quarry-creek .js) is discovered.
- **#71** (outdated): Recommend close. Referenced support packs long merged or superseded.
- **James-human decisions** still open: #138 (keep/gate/revert live engine changes from #134–#137), #133 (county kitchen / SAVE_VERSION 9), density call (ops/DENSITY.md), plus older #70/#69/#68/#67/#66/#65/#64/#63/#62.
- New bot-ready issues proposed this cycle for feel/latency probe, a11y checklist, and audio coherence ledger (user submit required to create).

## Prioritized next actions

1. Land #142 package.json cleanup (Structural).
2. Resolve or explicitly park james-human density / #138 / #133.
3. Land formal feel-probe, a11y-checklist, audio-ledger (bot-ready).
4. Merge freshest STATUS draft (#152) or this PR, then close duplicates.
5. Continue pure additions that strengthen the live loop without engine/save touch.

## Durable facts

- Main tip stable at `2f478965` since 2026-11-24.
- Vision intact: one person, death is a chapter (exactly 14 winters), Marble Vein sole plot, 320×240, localStorage, no party/romance/core crafting, density unmounted.
- Support packs remain optional archives.
- No force-push. All work on isolated branches.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge will produce a minimal header pointing to the new tip. Preserve expanded content by updating the writer or landing follow-ups.
