# Epic 0 — Spike: de-risk the broker integration

**Goal:** prove, in 1–2 days and before any production code, that the riskiest external assumptions hold: the Kite .NET SDK works on .NET 10, OAuth works with a localhost redirect, and the WebSocket can carry the instruments Quorum needs. The output is evidence, not product code. Spike code lives in `spikes/` and is deleted after the report is accepted.

**Constraints:** no orders are placed (no static IP in phase 1). Use the owner's real Kite developer app. Never commit credentials (`.env` only).

## Story 0.1 — Kite SDK, OAuth and REST smoke test on .NET 10

As the developer, I want to confirm the Kite SDK and the OAuth flow work on .NET 10 from my machine, so that the engine adapter design in the architecture is valid.

**Acceptance criteria**
1. A console app in `spikes/kite-smoke/` targets `net10.0` and references the current Zerodha KiteConnect .NET package (or documents the build error if it fails).
2. The login URL opens in a browser. After login, the redirect to `https://localhost/api/v1/broker/callback` (or the closest URL Kite accepts) yields a `request_token`. The spike exchanges it for an access token. The report records the exact redirect URL that worked (owner task O2).
3. With the token, the spike calls: profile, instruments dump (NSE, NFO, BSE, BFO), quote for NIFTY 50 / NIFTY BANK / SENSEX / INDIA VIX, 1-minute historical candles for one day, and net positions. It records each call's latency and any errors.
4. The report lists every SDK API that Quorum's architecture relies on (architecture §6.1), marked as works / broken / missing.
5. **Go/no-go:** if the SDK fails on .NET 10, the report estimates the effort for a thin own client (REST + WebSocket binary parser), and the architecture risk table is updated.

## Story 0.2 — WebSocket capacity and tick-shape measurement

As the developer, I want to know how many instruments one WebSocket connection can carry and what tick rate to expect, so that chain windows and ALL mode are sized correctly.

**Acceptance criteria**
1. During market hours, the spike subscribes in full mode to: the three indices, INDIA VIX, three near-month futures, the 8 sector indices, and ATM ± 15 strikes CE+PE for each of the three underlyings.
2. It logs the documented per-connection instrument limit, whether the subscription was accepted, ticks per second (p50/p95/max) per instrument class, and the size of full-mode packets with depth.
3. It measures reconnect behaviour: kill the network for 30 s, then confirm reconnect and resubscribe, and record the gap.
4. It records the order-update message shape (from a manual order the owner places in the Kite app, if the owner chooses to; otherwise it is documented from the Kite docs).
5. The findings are written to `docs/spikes/0-broker-integration.md`, with recommended values for `StrikesAroundATM` in single and ALL mode.
