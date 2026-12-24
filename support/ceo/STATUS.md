# PREINCARNATION: CEO Status

_Updated 2026-12-23T21:14:00Z. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. localStorage only. No accounts, no live geo or weather tax. |
| Density path | Not mounted. See ops/DENSITY.md. James-human decision. |
| Support packs | Isolated under support/grok-*; none mounted into live engine. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift. Sole plot enforced. One person. No romance/party/core crafting.

## Open work

### Pull requests (all draft, pure docs)
- #146–#152: overlapping STATUS.md expansions. All vision-aligned. Held as draft + CI pending. Recommend mark #152 ready and merge once green, or close #146–#151 as duplicates. Auto-rewrite will reset to minimal after merge.

### Issues
- #142 (bot-ready, priority 1): Collapse the six duplicate "test" scripts in package.json. Last wins; quarry-creek .js tests never run. Preserves prior coverage intent.
- #71 (bot-ready, outdated): Bring support-pack PRs up to main. Packs already merged; recommend close.
- James-human: #138 (ratify engine touches #134–#137), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), #62 (crafting), density call.

## QQ-VGEF (Industry Vanguard target 95%+)

Estimated band 86–90% (~87% weighted):

- **Primary Core (50%) ~90%**: Core loop solid (exact 14 winters, skill cap, marble tell + lantern gate, hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink, first-return stone). Gap: formal feel/latency probe harness.
- **Secondary (20%) ~75%**: Comfort/a11y settings present (#130). Gap: formal accessibility checklist/audit.
- **Structural Integrity (20%) ~91%**: Typecheck/build/tests green overall. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
- **Innovation (10%) ~88%**: Sole Marble Vein plot strongly enforced (theme.ts, Heart choices removed, density unmounted). Gaps: density call and james-human design decisions.

Gaps to 95%+: land #142; add formal feel-probe, a11y-checklist, audio-coherence ledger (bot-ready); resolve or park james-human density/#138/#133.

## Prioritized next actions

1. Close or merge STATUS drafts #146–#152 (mark #152 ready).
2. Resolve #142 package.json collapse (bot-ready).
3. Create/execute bot-ready issues for feel/latency probe harness, a11y checklist, audio coherence ledger.
4. James-human triage on density, #138, #133.

No vision drift. Density remains James-human. Support packs stay optional.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.
