# PREINCARNATION: CEO Status

_Updated 2026-12-23. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). No new commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (ops/DENSITY.md, james-human). Support packs isolated. No vision drift. |
| Density path | Not mounted. See ops/DENSITY.md. That call is James's. |
| Typecheck / build / tests | Green on main (test:game ~542+). #142 package.json duplicates: last "test" wins; quarry-creek .js tests not always discovered. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place (×1.35 once).
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate. Theme map enforces sole plot.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Feel polish landed: hitstop, ground steps, per-enemy strike notes, diagonal lunges, sip clink, first-return stone.
- Heart second-plot choices removed. County voices grant nothing.

## QQ-VGEF gap matrix (2026-12-23 audit)

Estimated band **86-90%** (weighted ~87%).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop, exact 14 winters, skill cap, marble tell, hitstop/ground steps/per-enemy notes solid. Gap: formal feel/latency probe harness. |
| Secondary | 20% | ~75% | Comfort/a11y settings and magnify present. Gap: no formal accessibility checklist or audit. |
| Structural Integrity | 20% | ~91% | Tests green overall, typecheck/build pass, CI stable. Tech debt: #142 package duplicates (quarry .js dead), pile of draft STATUS PRs, #71 outdated. |
| Innovation | 10% | ~88% | Sole-plot enforcement strong (theme.ts, no second plot). Reincarnation as chapter + Marble Vein unique. Gaps: density call (james-human), other design decisions. |

Gaps to 95%+: land #142 cleanup; formal feel/latency probe; a11y checklist; audio coherence ledger; James density + #138/#133 decisions; close or merge STATUS drafts.

## Open work

- Open PRs: draft #146–#152 (all pure docs STATUS expands; vision-aligned; held: draft + CI). Recommend mark freshest ready + merge once green, or close duplicates. Status-only; do not change the walk.
- Open issues: #142 bot-ready (package.json six duplicate "test" keys). #71 outdated (recommend close; packs merged). Multiple james-human: #138 (engine #134–#137 ratification), #133 (kitchen), #70 (winters/geo), #69 (loc), #68 (names), #67 (loop), #66 (carries), #65 (art), #64 (modes), #63 (food), #62 (crafting).
- Player-facing pulls that still conflict with main are not in this tip.

## Prioritized next actions

1. Close or merge the draft STATUS PRs (#146–#152) once CI green (or close duplicates).
2. Land #142: collapse package.json "test" keys so all named tests (including quarry-creek .js) run under npm test / test:game. Test count must not drop.
3. Bot-ready: formal feel/latency probe harness (measure hitstop, step audio, lunge timing; no engine change without approval).
4. Bot-ready: a11y checklist (pictureScale, reduced motion, high contrast, keyboard/gamepad, screen reader notes; document existing #130 comfort).
5. Bot-ready: audio coherence ledger (beds, hit notes, ground steps, talk; ensure no second plot cues).
6. James-human triage: density mounting, #138 engine ratification, #133 kitchen keep/gate/remove, other design calls.

No vision drift. Density remains James-human. Support packs stay isolated.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.
