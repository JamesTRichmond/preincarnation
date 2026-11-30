# PREINCARNATION: CEO Status

_Updated 2026-11-30T14:27:50Z. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`._

## Health of main (`2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. No party, romance or core crafting. 320×240 Canvas. localStorage only. No live geo or weather tax. |
| Density path | Not mounted. See ops/DENSITY.md; the call is james-human. |
| Support packs | Isolated from the live walk. No vision drift. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.

## Open work

- Draft PRs #146 and #147 are pure-docs STATUS expansions and vision-aligned. Both are held by draft status and unstable CI; no merges are pending. Once CI is green, mark the freshest ready and merge it, or close the duplicates.
- #142 is bot-ready: `package.json` has six duplicate `test` keys. The last wins, so quarry-creek `.js` tests never run through the game suite.
- #71 is outdated: its PRs have long since merged. Recommend closing it.
- James-human decisions remain open: #138 (engine #134–#137 ratification), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), and #62 (crafting).

## QQ-VGEF progress audit

Estimated overall band: **86–90%**. These are estimates, not formal measurement results.

| Area | Weight | Estimate | Evidence and gaps |
|---|---:|---:|---|
| Primary Core | 50% | ~90% | Gameplay feel includes hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink and first-return stone. Narrative pacing is locked to exactly 14 winters and selective bonds (lantern); progression keeps the skill cap and no HP scaling. The Marble Vein tell retains its lantern gate. A formal feel/latency probe harness is missing. |
| Secondary | 20% | ~75% | Comfort/accessibility settings such as `pictureScale` exist and UI chrome is clean. No formal accessibility checklist or audit yet. |
| Structural Integrity | 20% | ~91% | The last verified main gameplay baseline had green typecheck, build and game tests (~542+); CI has been stable overall. #142 leaves dead quarry tests and duplicate scripts, and PWA-plugin platform failures are known. The latest STATUS draft CI runs require action and have no jobs, so are not green. |
| Innovation | 10% | ~88% | Reincarnation and the sole Marble Vein are enforced in `theme.ts`; there is no second plot, Heart choices are removed, and density is unmounted. The density call and other james-human design decisions remain. |

## Gaps and next actions

To reach 95%+: #142 cleanup, a feel/latency probe, an accessibility checklist, an audio coherence ledger, and James's density and other decision calls.

1. Close the duplicate STATUS drafts or mark the freshest ready and merge after CI is green.
2. Collapse the duplicate `package.json` test scripts and restore quarry test coverage (#142, bot-ready).
3. Create bot-ready work for a feel/latency probe harness.
4. Create an accessibility checklist.
5. Create an audio coherence ledger.
6. Triage james-human decisions, including density, #138 and #133.

## Durable facts

- Bifrost #144 landed. This repo's rules win for work here.
- Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` is the STATUS rewrite after #145; there have been no new main commits since 2026-11-24.
- `SAVE_VERSION` is 9; the vision checklist holds on merged work. CEO automations are active.
- The last `package.json` `test` key wins and runs `test:game`.
- This file is rewritten by `node scripts/write-ceo-status.mjs`; a merge to main runs the same script and resets expansions to the minimal template. The rewrite records the SHA before its own commit, so its header can lag the resulting tip.
