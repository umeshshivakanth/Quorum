---
tracker_id: "KAN-39"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-39"
id: 3
type: story
title: "Signal confidence calculator"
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

# Signal confidence calculator

## Description

As the trader, I want a confidence number that reflects real agreement among the factors, so that "Strong" on weak agreement is visible as weak (FR-TE-4).

## Requirements

- **AC1:** Confidence = agreement (50%) + magnitude (30%) + freshness (20%), ported from `SignalConfidenceCalculator`.
- **AC2:** **Changed from legacy:** agreement uses **all non-abstaining factors** (including Momentum, Depth and OI-flow ROC, which the legacy version excluded), weighted by factor weight.
- **AC3:** The output includes a breakdown (agreeing, disagreeing, abstaining factor names).
- **AC4:** Tests: the legacy "3 NEUTRAL + 1 BEAR = 100%" regression stays fixed; a strong composite with mixed factors yields lower confidence than the legacy formula.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
