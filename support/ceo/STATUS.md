# PREINCARNATION: CEO Status

_Updated 2026-12-05. Main tip `2f478965b8cd771dee6a15ebd30477bc8d1f1e2a` (STATUS rewrite post-#145). Stable since 2026-11-24._

## Health of main (`2f478965`)

| Gate | Result |
|---|---|
| SAVE_VERSION | 9 |
| Vision | Marble Vein is the only plot. One person. Death is exactly fourteen winters. 320×240 SNES-coat. No accounts. Density unmounted. |
| Live engine | Intentional touches from #86 (marble tell), #104 (place/tell), #107 (HP non-scale), #109 (kitchen, SAVE 9), #15 (kit), #116 (PWA), #117 (theme), #127 (sole plot), #130 (comfort/audio), #131 (bag/grave/magnify/satchel), #134 (second lines), #135/#136 (hit/step audio), #137 (coat/glass/stone). No further drift. |
| Tests | `npm run test` resolves to `test:game` (last duplicate key wins). ~500+ tests claimed green historically. #142 open for cleanup. |
| Open PRs | Draft #146–#150 (pure docs STATUS expands). No live-impact PRs. |
| Open issues | #142 (bot-ready package.json duplicates), #71 (outdated, recommend close), multiple james-human decisions (#65–#70, #133, #138). |

## QQ-VGEF Progress Audit (2026-12-05)

Estimated band: **86–90%** (weighted).

| Pillar | Weight | Score | Notes / Gaps |
|---|---|---|---|
| Primary Core | 50% | ~90% | Walk/die/return solid. Marble Vein sole plot enforced. Feel polish landed (hitstop, ground step, tells). Gaps: formal latency/feel harness, narrative pacing probes, density call (James). |
| Secondary | 20% | ~75% | A11y comfort (#130), audio beds + per-hit/step, magnify. Gaps: formal a11y checklist, audio coherence ledger, UI polish audit. |
| Structural Integrity | 20% | ~91% | Tests green on main, no Sev1/2, SAVE_VERSION 9 stable, support packs isolated. Gaps: #142 package.json duplicate test keys (quarry .js never run), stale STATUS drafts. |
| Innovation | 10% | ~88% | Reincarnation as chapter + Marble Vein as only plot is distinctive and enforced. Gaps: optional agency depth (unmounted packs), James density decision. |

**Weighted estimate**: 0.5*90 + 0.2*75 + 0.2*91 + 0.1*88 ≈ 86.3% (band 86–90% holding).

## Prioritized next actions

1. **Bot-ready**: Collapse duplicate `test` keys in package.json (#142). Preserve all coverage including quarry.
2. **Bot-ready**: Feel/latency probe harness (measure hitstop, step, talk latency; no engine change without approval).
3. **Bot-ready**: A11y checklist (pictureScale, reduced motion, keyboard, contrast) against live walk.
4. **Bot-ready**: Audio coherence ledger (beds, hit voices, ground steps, talk notes — document and flag clashes).
5. **James-human**: Density path call (ops/DENSITY.md), #138/#133 engine-approval confirmations, #71 close as outdated.
6. **Docs**: Merge one STATUS expansion PR (#150 freshest) or close duplicates; keep auto-rewrite pattern.

## Still true

- Enemy max HP does not grow with the cycle. Tropoverse is one place.
- Skill on death stops at the ranks that are left. SAVE_VERSION is 9.
- Death is exactly fourteen winters. No live location and no weather tax.
- The marble tell keeps the lantern gate.
- The install shell is /manifest.webmanifest and /sw.js. It does not cache the save.
- Support archives stay beside the walk until the density call.
- No second plot. No party. No romance. No essential crafting/hunger.

This file is rewritten by `node scripts/write-ceo-status.mjs` on merge to main. Expansions like this one are for audit history; the minimal tip pointer is the live contract.
