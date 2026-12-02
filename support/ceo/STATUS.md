# PREINCARNATION: CEO Status

_Updated 2026-12-01 (nightly audit). Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`._

## Health of main (`2f478965`)

This is the STATUS rewrite after #145; there have been no new main commits since 2026-11-24.

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. No party, romance, or core crafting. 320×240 Canvas; localStorage only. No live geo or weather tax. No vision drift. |
| Density path | Not mounted. See `ops/DENSITY.md`; the call is james-human. Support packs remain isolated. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.

## Open work

- Draft PRs #146, #147, and #148 are pure documentation STATUS expansions, aligned with the vision. They are held as drafts with CI unstable or pending; no merges have occurred. After CI is green, mark the freshest (#148) ready and merge it, or close the duplicates.
- #142 is bot-ready: `package.json` has six duplicate `test` keys. The last wins (`npm test` runs `test:game`), leaving the quarry-creek `.js` tests unrun by the normal suites.
- #71 is outdated; recommend closing it.
- James-human decisions remain open: #138 (engine #134–#137 ratification), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), and #62 (crafting).

## QQ-VGEF nightly audit

Estimated overall band: **86–90%**. These are estimates, not formal audit results.

| Area | Weight | Estimate | Evidence and gaps |
|---|---:|---:|---|
| Primary Core | 50% | ~90% | Gameplay feel includes hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink, and the first-return stone. Pacing is locked to exactly 14 winters with selective bonds (lantern); progression has a skill cap and no enemy HP scaling. The Marble Vein tell retains its lantern gate. A formal feel/latency probe harness is missing. |
| Secondary | 20% | ~75% | Comfort and accessibility settings exist, including `pictureScale`, and UI chrome is clean. There is no formal accessibility checklist or audit. |
| Structural Integrity | 20% | ~91% | Typecheck, build, and game tests have been green overall (`test:game` ~542+); the last main CI run passed. Draft CI is not green: #148's latest run requires action and has no jobs. #142 leaves duplicate scripts and dead quarry tests; known PWA-plugin platform failures remain. |
| Innovation | 10% | ~88% | Reincarnation and the sole Marble Vein are strongly enforced in `theme.ts`; there is no second plot, Heart choices are removed, and density is unmounted. The density call and other james-human design decisions remain open. |

### Gaps to 95%+

#142 cleanup, a feel/latency probe, an accessibility checklist, an audio coherence ledger, and James's density and other decision calls.

### Prioritized next actions

1. Close or merge the STATUS drafts #146, #147, and #148 after green CI.
2. Collapse the duplicate `package.json` scripts under bot-ready #142.
3. Create bot-ready work for a feel/latency probe harness.
4. Create an accessibility checklist.
5. Create an audio coherence ledger.
6. Triage the james-human decisions.

## Durable facts

- Bifrost #144 landed; CEO automations are active.
- `SAVE_VERSION` is 9; the vision checklist holds on all merged work.
- The last duplicate `test` key makes `npm test` run `test:game`.
- `node scripts/write-ceo-status.mjs` rewrites this file to its minimal header and sections. A merge to main runs the same script, so expanded audits may be reset; the generated SHA can lag the rewrite commit itself.
