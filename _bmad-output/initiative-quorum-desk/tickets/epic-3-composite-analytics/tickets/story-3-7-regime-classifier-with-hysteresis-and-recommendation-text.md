---
tracker_id: "KAN-43"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-43"
id: 7
type: story
title: "Regime classifier with hysteresis and recommendation text"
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

# Regime classifier with hysteresis and recommendation text

## Description

As the trader, I want a stable regime label and a plain-language recommendation, so that I know which playbook applies right now (FR-TE-6, FR-TE-7, FR-TE-9, FR-TE-10).

## Requirements

- **AC1:** `RegimeClassifier` and `RegimeHysteresisTracker` ported nearly verbatim with their tests (2-bar hold, extreme-composite override), plus regime persistence time.
- **AC2:** Recommendation: bias, regime and a trade note with suggested strikes, produced by a pure function from the cycle's outputs.
- **AC3:** The established-direction state machine (5 voters, ±3 threshold, cooldowns) is ported with `DirectionResolverTests`.
- **AC4:** Multi-timeframe composite agreement (ALIGNED / MIXED and so on) is computed from the composite history per timeframe.
- **AC5:** Everything above is included in the `FactorCycle` event streamed to the App, and a CLI replay of an imported day prints a readable per-cycle summary.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
