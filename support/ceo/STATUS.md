# PREINCARNATION: CEO Status

_Updated 2027-01-01. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md; James-human). |
| Support packs | Isolated under support/grok-*; none mounted into live engine/save/route. |
| Tests / CI | Previously green; #142 package.json duplicate "test" keys still open (last wins; quarry .js tests not always discovered by npm test). |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift. Sole plot enforced. One person. No romance/party/core crafting.

## Open work (2027-01-01)

- Open PRs: draft #146–#152 (all pure docs STATUS expands against tip 2f478965; vision-aligned; held: draft + CI status). Recommend mark #152 ready for review and merge once CI green; close #146–#151 as duplicates.
- Open issues:
  - #142 (bot-ready, priority): Collapse six duplicate "test" scripts in package.json so all tests (including quarry-creek .js) run under npm test. Mechanical, no live touch.
  - #71 (bot-ready): Outdated; many listed PRs (#42, #49, #59 etc.) already merged. Recommend close.
  - James-human: #138 (ratify or revert #134–#137 engine/audio/feel changes), #133 (kitchen overlay / SAVE_VERSION 9), density call (ops/DENSITY.md), #70 (winters variance / geo), others on pacing/keepsakes.
- QQ-VGEF estimated band 86-90% (~87% weighted):
  - Primary Core (50%): ~90% — core loop, 14 winters exact, skill cap, marble tell, hitstop, ground steps, county voices solid. Gap: formal feel/latency probe harness.
  - Secondary (20%): ~75% — a11y comfort and magnify present; no formal checklist.
  - Structural Integrity (20%): ~91% — tests green historically, typecheck/build pass, no Sev1/2. Tech debt: #142 package duplicates, draft STATUS PRs, outdated #71.
  - Innovation (10%): ~88% — sole-plot enforcement strong, reincarnation as chapter + Marble Vein unique. Support packs abundant but unmounted.
- Prioritized next actions: land #142 package cleanup; resolve or park james-human density/#138/#133; add formal feel-probe, a11y-checklist, audio-ledger (bot-ready issues proposed); close or merge STATUS drafts.
- No vision drift. Density remains James-human. Live engine/save untouched without explicit approval.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. A future merge of this PR advances the living STATUS until the next rewrite.
