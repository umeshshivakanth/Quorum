---
tracker_id: "KAN-28"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-28"
id: 5
type: story
title: "Instrument catalogue sync"
parent: "epic-1-foundation"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: false
risk: medium
---

# Instrument catalogue sync

## Description

As the engine, I want an up-to-date instrument catalogue, so that tokens, lot sizes and option chains are never hard-coded (FR-MD-2, PRD Q9).

## Requirements

- **AC1:** A Quartz job at 08:30 IST (and on demand) downloads the Kite instruments dump for NSE, NFO, BSE and BFO, and upserts `market.instrument` with `as_of`.
- **AC2:** A resolver API returns: the index token for each underlying, the near-month future, the nearest expiry, and the option chain for ATM ± N strikes with lot size and tick size.
- **AC3:** The SENSEX/BANKEX BSE trading-symbol whitelist rule from the legacy resolver is ported, with tests.
- **AC4:** If the sync fails, the last good catalogue is used and the health page shows it as stale.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
