# PREINCARNATION: CEO Status

_Updated 2026-12-20. Main at `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). No commits since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. Density unmounted (james-human). |
| Tests | `npm run test` last-wins to `test:game` (see #142). Typecheck/build assumed green on tip. |
| Open PRs | 7 draft pure-docs STATUS expands (#146–#152). All held: draft + CI unstable/pending. Recommend mark freshest ready + merge, close duplicates. |
| Open issues | #142 (bot-ready package.json duplicates), #71 (outdated, recommend close), multiple james-human decisions (#65, #133, #138, density, etc.). |

## QQ-VGEF Gap Matrix (2026-12-20)

| Pillar | Weight | Estimate | Gaps / Notes |
|---|---|---|---|
| Primary Core (gameplay feel, progression, narrative pacing around sole Marble Vein plot, death-as-chapter) | 50% | ~90% | Feel/latency probe harness still formalized; county voices and ground-step audio landed; first-life line solid. No second plot. |
| Secondary (UI/accessibility, audio polish, visual comfort) | 20% | ~75% | Formal a11y checklist incomplete; audio coherence ledger (beds, hit voices, steps) needs audit; magnify/a11y settings exist but not fully verified. |
| Structural Integrity (tests, tech debt, stability, CI) | 20% | ~91% | #142 package.json six duplicate `test` keys (last wins; quarry tests dead); STATUS auto-rewrite keeps tip current; support packs isolated. |
| Innovation (reincarnation + Marble Vein unique job, selective bonds) | 10% | ~88% | Strong sole-plot enforcement (theme map, dissonance notes). Density path waiting on James. No romance/party/crafting core. |
| **Weighted band** | | **86-90% (~87%)** | Stable since mid-November. No vision drift. |

## Prioritized next actions

1. **Bot-ready:** Collapse package.json test scripts (#142) — highest structural impact, unblocks accurate coverage reporting.
2. **Bot-ready:** Formal feel/latency probe harness (measure hitstop, step audio, camera, reduced-motion on 320×240).
3. **Bot-ready:** A11y checklist pass (picture/text scale, high contrast, reduced flashing, stick side, screen reader notes for title/limbo).
4. **Bot-ready:** Audio coherence ledger (beds, strike voices, ground steps, talk notes — document mixer and freeze rules).
5. **James-human:** Density call (ops/DENSITY.md), #138/#133 engine/kitchen decisions, other open james-human items.
6. Close or mark-ready the draft STATUS PRs; close #71 as outdated.

Vision intact. Support archives stay beside the walk. Marble Vein remains the only plot. Death is a chapter. The job continues.
