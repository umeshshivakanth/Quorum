# 8. Core workflows
## 8.1 Daily start

```mermaid
sequenceDiagram
  participant Q as Quartz (App)
  participant U as User
  participant A as App
  participant K as Kite
  participant E as Engine
  Q->>A: 08:30 instrument sync
  Q->>U: 08:45 "Connect Kite" push/Telegram (if no valid token)
  U->>A: Click Connect → redirect to Kite login (user enters password + 2FA at Zerodha)
  K->>A: callback?request_token
  A->>K: generate session (api secret)
  A->>E: UpdateBrokerSession(token)
  E->>K: WS connect, subscribe, seed history
  E-->>A: Status: SEEDING → WARMING → READY
  Note over E: No emission until READY (all warm-up requirements met)
```

## 8.2 Engine cycle (every 30 s, inside the session actor)

1. `CycleTimer` message is dequeued, then `clock.Now` is read (injected).
2. Build a `SessionSnapshot` from owned state (candles, chain, VWAP/VP, futures depth, flows cache).
3. Factor calculators run, then the composite + EMA + label, then confidence.
4. Options analytics, structure and MTF, regime.
5. Each enabled strategy is asked for `IStrategy.Evaluate(snapshot)` → candidates.
6. `EmissionGate.Evaluate(candidate, snapshot, riskState)` → a Signal or a suppression record.
7. `ExitManager.Evaluate(positions, snapshot)` → exit commands → `OrderService`.
8. `Recorder` writes the cycle, signals and suppressions (one transaction plus the outbox).
9. Publish `FactorCycle` + events to stream subscribers.

On a 5-min slot boundary, the actor also snapshots OI/LTP for flow deltas and the OI/PCR series. At `DayBoundary`, `ResetForNewSession()` runs on every component, deterministically.

## 8.3 Manual order

`Browser → POST /orders (Idempotency-Key, confirm=true)` → `App` checks auth and writes the audit → `gRPC PlaceOrder` → `RiskManager` guards (time rules, kill switch, VIX, per-trade cap, lot size) → `OrderService` stores the PENDING order → `IBroker.Place` → `SENT` → Kite order update → `COMPLETE` with avg fill → `Position` created with SL/target computed from the **fill price** → event → SignalR. A rejection at any step returns problem+json with a code. Nothing is sent twice for the same key.

## 8.4 Replay / backtest

`POST /backtests {range, strategies, settingsVersion}` → a job runs in the **backtest worker** container: `ReplayHost` builds a `SessionActor` with `BarTimeClock` + `ParquetReplayFeed` + `MockBroker` + `FrictionModel`, and with the **same** gate and strategies → results are written to PG → UI. Parity test: replaying a recorded live day must reproduce the live FactorCycles and signals bit for bit (NFR-DET-2).

## 8.5 Ledger transfer (Wall #2)

Request → a `LedgerTransfer` row in PENDING with `executesAt = now + 24h` → the executor job every 60 s selects due rows `FOR UPDATE SKIP LOCKED` → **one transaction**: mark EXECUTED, update the `TradingCorpus` balance (concurrency token), write the audit and outbox → commit. Cancel is allowed only while PENDING and before `executesAt`.
