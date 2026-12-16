# PREINCARNATION: CEO Status

_Updated 2026-12-16. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145; no commits since 2026-11-24)._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. No live geo or weather. Density unmounted (james-human). |
| Tests | `test:game` green on last verified tip; package.json has six duplicate `"test"` keys (last wins; #142 open). |
| Open PRs | Draft STATUS expands #146–#152 only. No player-facing conflicts. |
| Issues | #142 bot-ready (package.json). #133/#138 james-human (kitchen, #134–#137 engine). #71 outdated. |

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is `/manifest.webmanifest` and `/sw.js`. It does not cache the save.
- Support archives stay beside the walk until the density call.
- Live touches from #86/#104/#107/#109/#15/#116/#117/#127/#130–#137 remain vision-aligned pending explicit James ratification on #138.

## QQ-VGEF Progress Audit (2026-12-16)

Estimated band: **86–90%** (weighted ~87%).

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core | 50% | ~90% | Core loop solid: wake on Middlebury Green, Maeve first step, shovel by stone, east the rest, die → 14 winters → return as self, Marble Vein sole plot. Feel polish (hitstop, ground steps, strike voices, tells) landed. Narrative pacing and onboarding still thin; formal latency/feel harness missing. |
| Secondary | 20% | ~75% | A11y comfort settings exist (#111/#130). Audio beds, steps, hits present. UI/chrome solid. Formal a11y checklist and audio coherence ledger not yet run. Magnify/scroll no door-mark preserved. |
| Structural Integrity | 20% | ~91% | SAVE_VERSION 9 stable, migrations respected. Tests green historically. Tech debt: package.json duplicate `test` keys (#142). Stale draft STATUS PRs. No Sev1/2. Browser smoke clean on last checks. |
| Innovation | 10% | ~88% | Reincarnation as chapter + Marble Vein as only job is distinctive and enforced (theme map, no second plot). Support packs dense but unmounted. Density path waiting on James. |

**Overall:** Vision fidelity high. No drift. Density unmounted. Primary Core strongest; Secondary and formal probes lag.

## Prioritized next actions

1. **Bot-ready:** Collapse package.json test keys (#142) — tooling only, preserves all coverage including quarry-creek.
2. **Bot-ready:** Feel/latency probe harness (isolated, no engine touch).
3. **Bot-ready:** A11y checklist + comfort audit (document + optional settings polish).
4. **Bot-ready:** Audio coherence ledger (beds, steps, hits, talk).
5. **James-human:** Density call (ops/DENSITY.md), kitchen ratification (#133), engine #134–#137 ratification (#138).
6. Close or mark-ready the draft STATUS PRs (#146–#152); prefer freshest expansion.
7. Formal re-score after probes land.

## Open work

Player-facing pulls that still conflict with main are not in this tip. Status-only pulls do not change the walk.

This file is rewritten by `node scripts/write-ceo-status.mjs`. A merge to main runs the same script. If this SHA is not the tip, the script has not run since the last merge.
