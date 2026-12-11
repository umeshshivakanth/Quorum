---
tracker_id: "KAN-38"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-38"
id: 2
type: story
title: "Composite, EMA smoothing and labels"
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

# Composite, EMA smoothing and labels

## Description

As the trader, I want a single −100..+100 composite with stable labels, so that the headline direction doesn't flicker (FR-TE-3, FR-TE-8).

## Requirements

- **AC1:** Composite = 100 × Σ wᵢ·(scoreᵢ/2) over the factors that did not abstain, with the weights of abstaining factors redistributed proportionally. The number of abstaining factors is part of the output.
- **AC2:** EMA with period `CompositeEmaPeriod` (10), **reset at session start**. The raw and smoothed values are both stored.
- **AC3:** Labels: ≥+40 Strong Bullish, ≥+10 Bullish, ≤−10 Bearish, ≤−40 Strong Bearish, otherwise Neutral. Thresholds are settings.
- **AC4:** A `FactorCycle` row is written every 30 s per underlying, with all inputs needed to recompute it (schema-versioned).
- **AC5:** Test: Monday's first cycle is not influenced by Friday's EMA (audit #4).

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
