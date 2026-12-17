# PREINCARNATION: CEO Status

_2026-12-17 QQ-VGEF progress audit. Main baseline: `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite after #145). No commits since 2026-11-24._

## Health

- **SAVE_VERSION 9.** The vision remains intact: the Marble Vein is the sole plot, there is one person, and death is exactly fourteen winters. The walk is 320×240; there are no accounts, live geolocation, or weather.
- The density path is **unmounted**; the support packs remain isolated from the live walk. [ops/DENSITY.md](../../ops/DENSITY.md) reserves the density decision for James.
- No vision drift. Tropoverse is one place; enemy max HP does not grow with the cycle; skill on death stops at the ranks that are left; the marble tell keeps the lantern gate. The install shell does not cache the save.

## Open work

- Draft PRs #146–#152 are overlapping, pure-docs STATUS expansions. Once CI is green, mark the freshest ready and merge it, or close the duplicates in favor of this audit. They do not change the walk.
- **#142, bot-ready:** `package.json` has six duplicate `test` keys; the last wins (`npm run test:game`). Quarry Creek `.js` tests are not discovered by the usual game or all-test commands. Land the package cleanup without touching the live engine or save.
- **#71 is outdated:** the support-pack PRs it tracks have merged. Recommend closing it; #142 separately tracks the remaining test-discovery gap.
- **James-human decisions remain open:** #138 (live engine changes), #133 (county kitchen and save), density, and the other vision calls. Density remains James-human, not permission to mount the packs.

## QQ-VGEF estimate

Estimated band: **86–90%**, weighted estimate **~87%**. These are judgment estimates, not measured completion; the gaps are unchanged in substance since the 2026-12-07 audit.

| Area | Weight | Estimate | Strengths and remaining gap |
|---|---:|---:|---|
| Primary Core | 50% | ~90% | Core loop, exactly fourteen winters, skill cap, marble tell, hitstop, ground steps, and county voices are solid. A formal feel/latency probe harness is still needed. |
| Secondary | 20% | ~75% | Accessibility comfort (#130) and magnify are present; there is no formal accessibility checklist. |
| Structural Integrity | 20% | ~91% | Game tests are green and typecheck/build have passed; no Sev1/2 is identified. Debt remains in #142, the draft STATUS PRs, and outdated #71. |
| Innovation | 10% | ~88% | Sole-plot enforcement is strong; reincarnation as chapter and the Marble Vein are distinctive. Support packs are abundant but unmounted. |

The last successful main CI run was on `8122a6f` before the STATUS-only rewrite to `2f478965`; the draft PRs still need green CI. #142 records the test-discovery limitation, so green tests do not imply those `.js` tests ran.

## Prioritized next actions

1. Land #142's package-script and test-discovery cleanup.
2. Resolve or explicitly park the James-human density, #138, and #133 decisions.
3. Land bot-ready issues for a formal feel/latency probe, an accessibility checklist, and an audio coherence ledger (created in this audit).
4. Close or merge the overlapping STATUS drafts after CI is green; close outdated #71.

## Living-status caveat

The main-branch CEO status workflow currently runs `scripts/write-ceo-status.mjs` and replaces this entire file after a merge. Preserving this expanded audit on main requires a separate change to that writer or workflow; this audit does not change either.
