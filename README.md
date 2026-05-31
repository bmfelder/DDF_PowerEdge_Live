# DDF — PowerEdge Live

**Quantitative edge analysis dashboard for ES & NQ futures day trading.**

Built on 505 RTH sessions (Jun 2024 – May 2026) of real ATAS export data. Tests fade vs continuation probability at key auction levels conditioned on prior day volume profile shape.

---

## Live Dashboard

**[→ Open DDF PowerEdge Live](https://YOUR-USERNAME.github.io/ddf-poweredge/)**

**[→ Open Full Research Report](https://YOUR-USERNAME.github.io/ddf-poweredge/fade_vs_continuation_report.html)**

---

## What's in Here

| File | Description |
|------|-------------|
| `index.html` | DDF — PowerEdge Live operational dashboard |
| `fade_vs_continuation_report.html` | Full research report — tabbed ES / NQ / Combined |

---

## Dashboard Features

- **Level Probability Dials** — fade vs continuation probability for all 7 key levels (VAH/VAL/POC/IBH/IBL/PDH/PDL)
- **Shape Breakdown** — click any level to see probability conditioned on prior day profile shape (D-shape, b-shape, p-shape, thin up/down)
- **Regime Tracker** — 24-month fade rate trend identifying rotational vs trending regimes
- **Top Setups Table** — highest-confidence fade and continuation conditions ranked by statistical weight
- **ES vs NQ Divergence** — side-by-side comparison highlighting instrument-specific edges
- **Order Flow Confirmation Stack** — AXIA methodology checklist for real-time entry confirmation
- **Instrument Filter** — toggle between ES only, NQ only, or combined

---

## Key Findings

| Condition | Fade Rate | Signal |
|-----------|-----------|--------|
| POC — any shape | 63.5% **continuation** | ★ p<0.0001 |
| PDL after thin-down day | **81.5% fade** | ★ p=0.001 |
| VAL after thin-down day | **77.4% fade** | ★ p=0.003 |
| IBH after b-shape | 68.6% **continuation** | ★ p<0.0001 |
| VAL after b-shape | **67.8% fade** | ★ p<0.0001 |
| PDL after b-shape | **66.0% fade** | ★ p=0.002 |
| NQ PDL after thin-down | **92.9% fade** | ★ p=0.001 |

---

## Methodology

- **Data:** ATAS RTH daily bar export — ES + NQ continuous futures
- **Date range:** Jun 13, 2024 – May 29, 2026 · 505 sessions per instrument
- **Touch definition:** Today's range within 0.2% of prior level
- **Fade/Continue:** Upper level: close below = fade. Lower level: close above = fade. POC: close within 0.3% = fade.
- **Profile shape:** Percentile-adaptive OHLCV classifier (33rd/67th thresholds)
- **Statistics:** Two-sided binomial vs 50% null · Wilson CI 95% · ★ p<0.01 · * p<0.05

---

## Research Roadmap

**Completed:**
- ✅ Phase 1 — RTH data foundation (ES + NQ 2yr)
- ✅ Phase 1 — Full statistical pipeline

**Next:**
- 🔜 Phase 2 — Open type classification (Open Drive / Test & Reject / Open Auction)
- 🔜 Phase 2 — Time-of-touch segmentation (AM vs PM)
- 🔜 Phase 2 — IB width classification
- 🔜 Phase 2 — Regime filter

**Planned:**
- Phase 3 — ATAS order flow integration
- Phase 4 — Tradeable rule codification
- Phase 5 — Live ATAS C# indicator
- Phase 6 — Quarterly edge maintenance

---

*ES + NQ RTH Data · Real ATAS Export · v4 · Jun 2024 – May 2026*
