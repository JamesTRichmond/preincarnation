# PREINCARNATION: CEO Status

_Updated 2026-12-04. Main tip at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). No new commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 Canvas. No accounts. No live geo or weather tax. No party / romance / core crafting. |
| Density path | Not mounted. See ops/DENSITY.md. James-human decision. |
| Support packs | Isolated under support/grok-*. No unintentional live impact. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live feel: hitstop, ground steps, per-enemy hit notes, diagonal lunges, sip clink, first-return stone all present.

## QQ-VGEF Gap Matrix (estimated 86-90%)

| Pillar | Weight | Score | Notes / Gaps to 95%+ |
|---|---|---|---|
| Primary Core | 50% | ~90% | Feel strong; narrative pacing locked. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Comfort settings exist. Gap: formal a11y checklist and audit. |
| Structural Integrity | 20% | ~91% | Tests green overall. Gap: #142 package.json duplicate "test" keys (quarry .js never run); known PWA platform flakes. |
| Innovation | 10% | ~88% | Sole Marble Vein enforced. Gaps: density call + remaining james-human decisions. |

**Overall band: 86-90%.** Primary path to 95%+: land #142, add feel probe, a11y checklist, audio coherence ledger, and clear james-human calls.

## Open work

### Pull requests (all draft pure-docs STATUS expands)
- #150 (freshest, 2026-12-02 audit) — draft, CI unstable. Recommend mark ready + merge once green.
- #146, #147, #148, #149 — older duplicates. Recommend close.

### Issues
- **bot-ready #142**: Collapse six duplicate "test" scripts in package.json so quarry-creek tests run (or are explicitly preserved). Priority 1.
- **bot-ready #71**: Outdated (referenced packs already merged). Recommend close.
- **james-human**: #138 (ratify engine touches #134–#137), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), #62 (crafting).

## Prioritized next actions
1. Mark #150 ready and merge (or close duplicates) once CI green.
2. Execute #142 package.json cleanup.
3. Bot-ready: formal feel/latency probe harness (no engine.ts touch preferred).
4. Bot-ready: a11y checklist + audit ledger.
5. Bot-ready: audio coherence ledger.
6. James-human triage on density and open design calls.

## Durable facts
- Bifrost pointer (#144) landed.
- Auto-rewrite (`scripts/write-ceo-status.mjs`) resets expansions to minimal on merge; this file is the intentional expansion.
- CEO automations active.
- Vision Checklist holds on all merged work. No vision drift.
- package.json last-wins "test" = test:game.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.
