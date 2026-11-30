# PREINCARNATION: CEO Status

_Updated 2026-11-29. Main at `2f47896`._

## Health of main (`2f47896`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. No party, romance, or core crafting. 320×240. Saves use localStorage. No accounts. No live geo or weather. |
| Density path | Not mounted. See ops/DENSITY.md. That call is James's. |
| Support packs | Isolated from the live game. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.

## Open work

As of the 2026-11-29 nightly review, the only open PR was #146, a draft STATUS expansion. It is vision-aligned and docs-only; its blockers are draft status and unstable/pending CI. No merges were made.

- #142 is open and `bot-ready`: six duplicate `test` keys in `package.json` leave the last one (`npm run test:game`) in effect, so the quarry-creek `.js` tests are not discovered.
- #71 is outdated; recommend closing it. Multiple `james-human` decisions remain, including #138, #133, and #70.

## QQ-VGEF

Estimated overall: 86–90%. Primary Core ~90%, Secondary ~75%, Structural ~90–92%, Innovation ~88%.

Gaps: #142, a feel/latency harness, an accessibility checklist, an audio coherence ledger, and James's density and decision calls.

## Prioritized backlog

1. #142: clean up duplicate test keys and restore quarry-creek test discovery.
2. Feel/latency probe.
3. Accessibility checklist.
4. Audio coherence ledger.
5. James-human decisions, including density, #138, #133, and #70.

## Durable facts

- Current main tip: `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`, the STATUS rewrite after #145. The auto-rewritten header previously recorded `8122a6f`.
- The bifrost pointer landed in #144; this repository's rules win for work here.
- This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script, resetting expansions to the minimal template; the generated SHA can refer to the commit before the rewrite commit.
- No vision drift. CEO automations are active.
