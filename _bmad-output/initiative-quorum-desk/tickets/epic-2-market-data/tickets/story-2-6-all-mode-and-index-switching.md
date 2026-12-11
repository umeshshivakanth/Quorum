---
tracker_id: "KAN-35"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-35"
id: 6
type: story
title: "ALL mode and index switching"
parent: "epic-2-market-data"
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

# ALL mode and index switching

## Description

As the trader, I want to watch all three indices at once and switch focus quickly, so that I don't miss a move in BANKNIFTY while focused on NIFTY (FR-MD-1).

## Requirements

- **AC1:** The Engine runs one actor per enabled underlying (NIFTY, BANKNIFTY, SENSEX). The gRPC `SetActiveIndex` changes only which one is in focus for the UI; all keep running.
- **AC2:** In ALL mode the chain window per underlying uses the reduced size recommended by Story 0.2, so the total stays under the WebSocket cap.
- **AC3:** INDIA VIX and the 8 sector indices are shared feeds available to every actor.
- **AC4:** The NIFTY/BANKNIFTY correlation inputs (% change vs prior close) are available to the analytics layer (FR-MD-6).

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
