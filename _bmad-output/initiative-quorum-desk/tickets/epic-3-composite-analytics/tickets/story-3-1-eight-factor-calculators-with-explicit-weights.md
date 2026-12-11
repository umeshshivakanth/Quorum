---
tracker_id: "KAN-37"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-37"
id: 1
type: story
title: "Eight factor calculators with explicit weights"
parent: "epic-3-composite-analytics"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: false
risk: high
---

# Eight factor calculators with explicit weights

## Description

As the trader, I want each factor computed independently and visibly, so that I can see why the composite says what it says (FR-TE-1, FR-TE-2).

## Requirements

- **AC1:** Pure calculators in `Engine.Core`: Momentum (3-min decayed rolling window, dead zone 0.05%, ±0.15% → ±2), OI/PCR (futures build-up/covering logic with 0.15%/0.30% denominators, roll dampening above 20%, PCR term `clamp((PCR−1)×5, ±1)`), VWAP (trend score), Breadth, IV Skew, FII/DII (±500/±200 Cr), Depth (with velocity bonus, 0 when stale), OI-flow ROC.
- **AC2:** Each returns a score in −2..+2, **or ABSTAIN** when its inputs are missing or stale. ABSTAIN is never 0.
- **AC3:** The weights are explicit settings that must sum to 1.0 (validated on start). The defaults equal the legacy **effective** weights: Momentum 0.154, OI/PCR 0.194, VWAP 0.138, Breadth 0.100, IV skew 0.092, FII/DII 0.092, Depth 0.150, OI-flow ROC 0.080.
- **AC4:** Ported legacy tests (`TrendEngineTests`, `VwapScoreTests`) pass, except where a test encodes a known defect; each such case is listed in the story's dev notes.
- **AC5:** The PCR series comes from `market.oi_snapshot` written on 5-min slot boundaries, not from a CSV file.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
