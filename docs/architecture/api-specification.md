# 5. API specification
## 5.1 gRPC: App ↔ Engine (`proto/engine.proto`)

```proto
service EngineControl {
  rpc GetStatus(Empty) returns (EngineStatus);                    // sessions, warm-up, broker, feed lag
  rpc StreamSession(StreamRequest) returns (stream SessionEvent); // snapshot first, then diffs and events
  rpc PlaceOrder(PlaceOrderCommand) returns (CommandResult);      // idempotency_key required
  rpc ExecuteStrategy(StrategyCommand) returns (CommandResult);   // multi-leg with leg-failure policy
  rpc ClosePosition(CloseCommand) returns (CommandResult);
  rpc CloseAll(CloseAllCommand) returns (CommandResult);
  rpc ResetKillSwitch(ResetCommand) returns (CommandResult);      // needs a reason, audited
  rpc SetActiveIndex(IndexCommand) returns (CommandResult);       // incl. ALL mode
  rpc ApplySettings(SettingsVersion) returns (CommandResult);     // risk changes rejected mid-session unless confirmed
  rpc UpdateBrokerSession(BrokerToken) returns (CommandResult);   // after the daily OAuth
}
// SessionEvent oneof: Snapshot | FactorCycle | ChainDelta | CandleUpdate | SignalEvent |
//   GateSuppression | OrderEvent | PositionEvent | RiskEvent | ReversalWatch | AlertEvent | Health
```

## 5.2 SignalR hub (`/hubs/live`), browser-facing

- Server → client: `snapshot(index, SessionSnapshotDto)`, `cycle(FactorCycleDto)`, `candle(CandleDto)`, `chain(ChainDeltaDto)`, `signal(SignalDto)`, `order(OrderDto)`, `position(PositionDto)`, `risk(RiskStateDto)`, `alert(AlertDto)`, `health(HealthDto)`.
- Client → server: `subscribe(index | "ALL")`, `unsubscribe`. **No order commands over SignalR.** Orders go through REST so they get CSRF protection, idempotency and audit.
- Throttling: ticks are coalesced to ≤4 updates/s per widget group; the chain is sent as deltas.

## 5.3 REST (`/api/v1`, OpenAPI generated)

| Area | Endpoints (abridged) |
|---|---|
| Auth | `POST /auth/login`, `POST /auth/2fa`, `POST /auth/logout`, `GET /me` |
| Broker | `GET /broker/login-url`, `GET /broker/callback` (Kite redirect), `GET /broker/status` |
| Orders | `POST /orders` (Idempotency-Key header, `confirm=true` required), `POST /strategies/execute`, `POST /positions/{id}/close`, `POST /positions/close-all`, `GET /orders`, `GET /positions` |
| Risk | `GET /risk`, `POST /risk/kill-switch/reset` |
| Signals | `GET /signals?from&to&source&status`, `GET /signals/{id}` (incl. gate verdict), `GET /suppressions` |
| Market | `GET /candles?underlying&tf&from&to`, `GET /cycles?...`, `GET /instruments/search` |
| Chart | `GET/PUT /chart-prefs/{underlying}`, `GET/POST/DELETE /price-alerts` |
| Pre-market | `GET /premarket/today`, `POST /premarket/refresh`, `GET /premarket/accuracy` |
| AI | `POST /ai/advice` (manual), `GET /ai/advice`, `GET /ai/accuracy`, `PUT /ai/settings` |
| Journal | CRUD `/journal`, `POST /journal/import-kite` |
| History | `GET /recommendations`, `GET /analytics/summary`, `GET /exports/{kind}?format=csv|xlsx|parquet` |
| Backtest | `POST /backtests` (async job), `GET /backtests/{id}`, `GET /backtests/{id}/trades`, `POST /history/fetch` |
| Ledger | `/ledger/sips`, `/ledger/sips/{id}/review|pause|resume|trim|begin-exit|confirm-exit`, `/ledger/screener`, `/ledger/snapshots`, `/ledger/sector-scans`, `/ledger/schedules`, `/ledger/trades`, `/ledger/scanner`, `/ledger/corpus`, `/ledger/transfers`, `/ledger/asm`, `/ledger/journals/{year}/{sip|trade}` |
| Admin | `GET /health`, `GET/PUT /settings`, `GET /audit`, `GET /logs` |

Errors follow RFC 9457 `application/problem+json` with a `code` (e.g. `RISK_KILL_SWITCH`, `ORDER_TIME_RULE`, `WALL_SYMBOL_OVERLAP`).
