---
tracker_id: "KAN-41"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-41"
id: 5
type: story
title: "Gamma exposure, gamma risk and position Greeks"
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

# Gamma exposure, gamma risk and position Greeks

## Description

As the trader, I want dealer gamma and my own Greeks, so that I know when the market may pin or whip and what my positions are exposed to (FR-TE-5, FR-OA-2, FR-OA-12).

## Requirements

- **AC1:** Black-Scholes pricing, IV solve and Greeks ported from `OptionMath` (own erf approximation), with the legacy tests.
- **AC2:** Per-strike GEX and net GEX; gamma risk Stable / Watch / Risk using the legacy rule (GEX, ATM distance, ATM IV change).
- **AC3:** Position and portfolio delta, gamma, theta and vega for open positions (positions come from Epic 8; until then, the calculator is tested with fixtures).
- **AC4:** Theta-burn and vega-crush warnings from the `RiskManagement.Greeks` settings.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
