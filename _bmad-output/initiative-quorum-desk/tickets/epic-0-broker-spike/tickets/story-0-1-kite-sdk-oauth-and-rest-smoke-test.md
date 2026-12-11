---
tracker_id: "KAN-22"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-22"
id: 1
type: story
title: "Kite SDK, OAuth and REST smoke test on .NET 10"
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

# Kite SDK, OAuth and REST smoke test on .NET 10

## Description

As the developer, I want to confirm the Kite SDK and the OAuth flow work on .NET 10 from my machine, so that the engine adapter design in the architecture is valid.

## Requirements

- **AC1:** A console app in `spikes/kite-smoke/` targets `net10.0` and references the current Zerodha KiteConnect .NET package (or documents the build error if it fails).
- **AC2:** The login URL opens in a browser. After login, the redirect to `https://localhost/api/v1/broker/callback` (or the closest URL Kite accepts) yields a `request_token`. The spike exchanges it for an access token. The report records the exact redirect URL that worked (owner task O2).
- **AC3:** With the token, the spike calls: profile, instruments dump (NSE, NFO, BSE, BFO), quote for NIFTY 50 / NIFTY BANK / SENSEX / INDIA VIX, 1-minute historical candles for one day, and net positions. It records each call's latency and any errors.
- **AC4:** The report lists every SDK API that Quorum's architecture relies on (architecture §6.1), marked as works / broken / missing.
- **AC5:** **Go/no-go:** if the SDK fails on .NET 10, the report estimates the effort for a thin own client (REST + WebSocket binary parser), and the architecture risk table is updated.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-0-broker-spike/epic-0-broker-spike.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-0-spike-broker-integration.md
