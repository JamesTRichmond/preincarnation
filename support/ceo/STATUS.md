# PREINCARNATION: CEO Status

_Updated 2026-12-22. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 Canvas. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md james-human). Support packs isolated. No vision drift. |
| Density path | Not mounted. See ops/DENSITY.md. That call is James's. |
| Tests / CI | Typecheck/build green. test:game discovers most coverage (last-wins on package.json "test" key). No Sev1/2. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel polish (hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink, first-return stone, county second lines) is on main and vision-aligned.

## Open work

- Draft PRs #146–#152: pure docs STATUS expands (vision-aligned). Recommend mark freshest ready + merge once CI green, or close duplicates. Auto-rewrite will reset expansions to minimal on merge; preserving audit matrix requires workflow change or separate living doc.
- #142 (bot-ready): Collapse six duplicate "test" scripts in package.json so last-wins does not hide quarry-creek .js tests. Priority structural debt.
- #71 (bot-ready): Outdated (referenced packs merged). Recommend close.
- James-human open: #138 (engine #134–#137 ratification), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), #62 (crafting), density call.

Player-facing pulls that still conflict with main are not in this tip. Status-only pulls do not change the walk.

## QQ-VGEF Progress Audit (2026-12-22)

Estimated band **86–90%** (weighted ~87%). No material change since 2026-11-24 tip. Gaps are polish and process, not vision.

| Pillar | Weight | Estimate | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, exact 14 winters, skill cap, marble tell + lantern gate, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Comfort/a11y settings and magnify present. Gap: formal accessibility checklist / audit. |
| Structural Integrity | 20% | ~91% | Tests green overall, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates (quarry tests dead), draft STATUS PRs, outdated #71. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong (theme.ts, Heart choices removed, density unmounted). Reincarnation as chapter + Marble Vein unique. Gaps: density call and james-human design decisions. |

### Prioritized next actions

1. Land #142 package.json collapse (bot-ready; preserves all previously listed coverage).
2. Resolve or park james-human density / #138 / #133 (and related) so live engine/save state is ratified.
3. Bot-ready: formal feel/latency probe harness (measure hitstop, step audio, input latency on 320×240).
4. Bot-ready: a11y checklist against existing comfort settings (pictureScale, reduced motion, high contrast, etc.).
5. Bot-ready: audio coherence ledger (beds, hit voices, ground steps, talk notes — ensure no clipping or dead paths).
6. Close or merge STATUS draft PRs; consider separating living audit matrix from auto-rewrite minimal header.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge. The expansion above is the 2026-12-22 QQ-VGEF record.
