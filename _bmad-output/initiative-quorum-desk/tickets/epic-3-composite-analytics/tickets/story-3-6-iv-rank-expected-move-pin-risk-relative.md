---
tracker_id: "KAN-42"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-42"
id: 6
type: story
title: "IV rank, expected move, pin risk, relative strength and correlation"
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

# IV rank, expected move, pin risk, relative strength and correlation

## Description

As the trader, I want the volatility and cross-index context, so that I know whether a move has room left (FR-OA-6, FR-OA-8..11, FR-OA-13, FR-MD-6).

## Requirements

- **AC1:** IV percentile of ATM IV against its stored history, with a regime label.
- **AC2:** Expected move from the ATM straddle, the % of it used so far, and actual vs expected range.
- **AC3:** Pin risk on expiry days (proximity to max pain and to high-OI strikes).
- **AC4:** NIFTY vs BANKNIFTY relative strength (leader, RS score, verdict) and correlation status (DIVERGING >0.5%, CONVERGING <0.2%, otherwise NORMAL).
- **AC5:** Volume surge (level, ratio) and volatility contraction (sideways prediction).

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-3-composite-analytics/epic-3-composite-analytics.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md
