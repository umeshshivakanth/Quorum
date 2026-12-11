---
tracker_id: "KAN-40"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-40"
id: 4
type: story
title: "OI, PCR, max pain, walls and divergence"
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

# OI, PCR, max pain, walls and divergence

## Description

As the trader, I want the options-positioning picture computed each cycle, so that I know where support and resistance sit (FR-OA-1..5, FR-OA-7).

## Requirements

- **AC1:** Per cycle: PCR and its trend, max pain strike and the spot-to-max-pain delta, per-strike CE/PE OI, change in OI vs the session open and vs the previous 5-min slot, and an OI interpretation (fresh longs, short covering, long unwinding, short build-up).
- **AC2:** OI walls: top-N OI strikes as support and resistance, with distance from spot in % and points.
- **AC3:** Price-OI divergence: type and description.
- **AC4:** Order-flow imbalance for CE and PE from 5-min slot deltas.
- **AC5:** Golden tests against at least 3 imported days from Story 2.7.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
