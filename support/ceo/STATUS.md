# PREINCARNATION: CEO Status

_Updated 2026-12-31T14:28:00Z. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a`._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is fourteen winters. 320×240. No accounts. No live geo or weather. |
| Density path | Not mounted. See ops/DENSITY.md. That call is James's. |
| Typecheck / build / tests | Green on main tip. test:game covers core suite. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No vision drift. Sole plot enforced. One person. No party / romance / core crafting.

## Open work

Open draft PRs #146–#152 are pure docs STATUS expansions (vision-aligned). Recommend mark the freshest ready + merge once CI green, or close duplicates. No live impact.

Open issues:
- #142 (bot-ready): Collapse six duplicate "test" keys in package.json; last wins so quarry-creek .js tests never run.
- #71 (bot-ready, outdated): Bring old support-pack PRs up to main — those PRs long merged; recommend close.
- James-human: #138 (engine #134–#137 ratification), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), #62 (crafting).

## QQ-VGEF gap matrix (2026-12-31 audit)

Estimated band **86–90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Strong feel (hitstop, ground steps, per-enemy notes, diagonal lunges, sip clink, first-return stone). Narrative pacing locked to exact 14 winters + selective bonds (lantern). Progression (skill cap, no HP scaling). Marble Vein tell with lantern gate. **Gap:** formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Comfort/a11y settings exist (pictureScale etc.). UI chrome clean. **Gap:** no formal accessibility checklist or audit. |
| Structural Integrity | 20% | ~91% | Typecheck/build/tests green overall. CI stable. **Gaps:** #142 package.json duplicates (dead quarry tests), known PWA-plugin platform failures. |
| Innovation | 10% | ~88% | Reincarnation + sole Marble Vein strongly enforced (theme.ts, no second plot, Heart choices removed, density unmounted). **Gaps:** density call and james-human design decisions. |

Weighted: 0.5×90 + 0.2×75 + 0.2×91 + 0.1×88 ≈ 87%.

## Prioritized next actions

1. Close or merge STATUS draft PRs #146–#152 (pure docs; freshest preferred once CI green).
2. Resolve #142 package.json collapse (bot-ready; tooling only).
3. Bot-ready: formal feel/latency probe harness (measure hitstop, step audio, input latency on 320×240).
4. Bot-ready: a11y checklist and audit (keyboard, high-contrast, reduced motion, scale).
5. Bot-ready: audio coherence ledger (beds, hit notes, ground steps, talk).
6. James-human triage on density, #138/#133, and other design calls.

## Durable facts

- Main tip stable at 2f478965 since 2026-11-24 STATUS rewrite post-#145.
- Bifrost pointer (#144) landed; this repo's rules win.
- Auto STATUS rewrite resets expansions to minimal header.
- CEO automations active.
- package.json last-wins "test" = test:game.
- SAVE_VERSION 9. Vision checklist holds on all merged work. No second plot.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.
