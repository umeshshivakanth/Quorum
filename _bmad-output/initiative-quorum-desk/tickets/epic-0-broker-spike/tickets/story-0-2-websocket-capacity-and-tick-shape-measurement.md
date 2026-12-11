---
tracker_id: "KAN-23"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-23"
id: 2
type: story
title: "WebSocket capacity and tick-shape measurement"
parent: "epic-0-broker-spike"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: true
risk: high
---

# WebSocket capacity and tick-shape measurement

## Description

As the developer, I want to know how many instruments one WebSocket connection can carry and what tick rate to expect, so that chain windows and ALL mode are sized correctly.

## Requirements

- **AC1:** During market hours, the spike subscribes in full mode to: the three indices, INDIA VIX, three near-month futures, the 8 sector indices, and ATM ± 15 strikes CE+PE for each of the three underlyings.
- **AC2:** It logs the documented per-connection instrument limit, whether the subscription was accepted, ticks per second (p50/p95/max) per instrument class, and the size of full-mode packets with depth.
- **AC3:** It measures reconnect behaviour: kill the network for 30 s, then confirm reconnect and resubscribe, and record the gap.
- **AC4:** It records the order-update message shape (from a manual order the owner places in the Kite app, if the owner chooses to; otherwise it is documented from the Kite docs).
- **AC5:** The findings are written to `docs/spikes/0-broker-integration.md`, with recommended values for `StrikesAroundATM` in single and ALL mode.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-0-broker-spike/epic-0-broker-spike.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-0-spike-broker-integration.md
