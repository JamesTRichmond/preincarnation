# PREINCARNATION: CEO Status

_Updated 2026-12-03T21:15:00Z. Main at `2f47896`._

## Health of main (`2f47896`)

2026-12-03 QQ-VGEF progress audit. Current main tip:
`2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`, the STATUS rewrite
post-#145. No new main commits since 2026-11-24.

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Intact: Marble Vein is the sole plot. One person. Death is exactly fourteen winters. No party, romance, or core crafting. 320×240 Canvas. localStorage only; no accounts, live geo, or weather tax. |
| Density path | Not mounted. See ops/DENSITY.md (james-human). That call is James's. |
| Support packs | Isolated beside the live walk; no vision drift in merged work. |
| Validation baseline | Typecheck, build, and game tests reported green overall (`test:game` ~542+). CI configuration remains stable; draft PR checks are unstable/pending, with current runs requiring approval. Known PWA-plugin platform failures remain separate. No fresh suite run for this docs-only audit. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.

## Open work

Player-facing pulls that still conflict with main are not in this tip. Status-only pulls do not change the walk.

### Open PRs

| PR | Scope | Disposition |
|---|---|---|
| #146 | Pure docs: STATUS expansion; vision-aligned | Draft; held for draft status and unstable/pending CI |
| #147 | Pure docs: STATUS expansion; vision-aligned | Draft; held for draft status and unstable/pending CI |
| #148 | Pure docs: STATUS expansion; vision-aligned | Draft; held for draft status and unstable/pending CI |
| #149 | Pure docs: STATUS expansion; vision-aligned | Draft; held for draft status and unstable/pending CI |
| #150 | Pure docs: STATUS expansion; vision-aligned | Draft; held for draft status and unstable/pending CI |

No merges. Recommend marking the freshest STATUS expansion (#150 or this one) ready and merging
only after CI is green, or closing duplicate drafts. This audit does not
authorize or perform a merge.

### Open issues

- #142 — bot-ready: `package.json` has six duplicate `"test"` keys.
  Last wins: the effective `test` is `npm run test:game`, whose globs omit
  the quarry-creek `.js` tests. Those tests never run through `npm test`.
- #71 — outdated; recommend closing (referenced PRs have landed).
- James-human decisions remain open: #138 (engine), #134–#137 (ratification),
  #133 (kitchen), #70 (winters/geo), #69 (location), #68 (names), #67 (loop),
  #66 (carries), #65 (art), #64 (modes), #63 (food), and #62 (crafting).
  These are decision gates, not permission to add live systems.

## QQ-VGEF estimate

Estimated band: **86–90%**, not a formal measured certification. The weighted
point estimates below give ~86.9%; validation claims describe the prior
baseline, not new test results from this audit.

| Dimension | Weight | Estimate | Evidence and remaining gap |
|---|---|---|---|
| Primary Core | 50% | ~90% | Strong gameplay feel: hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink, and first-return stone. Narrative pacing is locked to exactly fourteen winters and selective bonds (lantern). Progression preserves the skill cap and no enemy HP scaling; the Marble Vein tell retains its lantern gate. Gap: a formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Prior comfort/a11y settings, including `pictureScale`, exist; UI chrome is clean. Gap: no formal accessibility checklist or audit. |
| Structural Integrity | 20% | ~91% | Typecheck/build/tests green overall on the reported baseline (`test:game` ~542+); stable CI configuration does not imply green checks on the draft PRs. Gaps: #142 duplicate scripts and dead quarry test coverage, plus known PWA-plugin platform failures. |
| Innovation | 10% | ~88% | Reincarnation and the sole Marble Vein are strongly enforced through `theme.ts`: no second plot, Heart choices removed, density unmounted. Gaps: James's density call and other james-human design decisions. |

### Gaps to 95%+

- #142 script cleanup and restoration of quarry-creek test coverage.
- Formal feel/latency probe harness.
- Accessibility checklist and audit.
- Audio coherence ledger.
- James's density call and outstanding design decisions.

## Prioritized next actions

1. Resolve STATUS drafts #146–#150: mark the freshest ready and merge
   after green CI, or close duplicates.
2. Take bot-ready #142: collapse duplicate `package.json` test keys and restore
   intended coverage in a separate code PR.
3. New bot-ready: feel/latency probe harness (isolated, no engine touch).
4. New bot-ready: a11y checklist and audit (isolated).
5. New bot-ready: audio coherence ledger (isolated).
6. Request James-human triage of density and the open decision issues above.

## Durable facts

- Bifrost #144 landed; CEO automations are active.
- The auto-rewrite resets expanded audits to the minimal status.
- `package.json` is last-wins: effective `"test"` = `npm run test:game`.
- SAVE_VERSION is 9; the vision checklist holds on all merged work.
- Support packs remain isolated, and density remains unmounted pending James.
- No vision drift observed. Marble Vein remains the sole plot.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main
runs the same script and resets expansions to its minimal template. The SHA
above identifies the main tip audited here, not this documentation branch's
commit. Preserve this dated expansion in PR history; do not change live files
or the rewrite script as part of this audit.
