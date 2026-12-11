# 4. Domain and data models
Core domain types, shared conceptually between C# and TypeScript (TS is generated from proto/OpenAPI).

## 4.1 Market (Engine)

- **Instrument**: token, exchange, tradingsymbol, underlying, type (INDEX/FUT/CE/PE), strike, expiry, lotSize, tickSize. Synced daily from the Kite dump.
- **Candle**: underlying, timeframe (1m/5m/15m/1h/1d), openTime (UTC), OHLC, volume (futures volume for indices), oi.
- **SessionSnapshot** (immutable, one per cycle): sessionId, asOf, spot, future, vix, candles by TF (ring buffers), chain (per strike: CE/PE LTP, OI, ΔOI, IV, greeks), profiles (VWAP, VP), structure per TF, warm-up status.
- **FactorCycle**: sessionId, asOf, the eight factor scores, rawComposite, composite (EMA), label, confidence and its breakdown, gammaRisk, regime, gate inputs. One row per 30-s cycle.
- **SignalCandidate**: strategyId, direction, instrument hint, reasons, evidence, invalidation, targets.
- **Signal** (after the gate): id, candidate, gate verdict (passed/suppressed + reason codes), mode (live/shadow), lifecycle (EMITTED → ACTIVE → EXITED / INVALIDATED / EXPIRED), outcome.
- **GateVerdict**: per check `{name, result: PASS|FAIL|ABSTAIN, detail}`, required vs passed, final decision.

## 4.2 Execution (Engine)

- **Order**: id (idempotency key), signalId?, brokerOrderId, tradingsymbol, side, qty, product, type, status (PENDING → SENT → OPEN → COMPLETE / REJECTED / CANCELLED), avgFillPrice, timestamps, origin (MANUAL / AUTO_EXIT / STRATEGY_LEG).
- **Position**: tradingsymbol, qty, avgPrice, ltp, unrealised/realised P&L, SL, target, trailing state, highWaterMark, source (APP / BROKER_SYNC), mode (live/paper).
- **RiskState** (per day): dailyPnl, consecutiveLosses, openCount, killSwitch {halted, reason, at, resetBy}, vix guard state.

## 4.3 Research (Engine/App)

- **StrategyLedgerEntry**: strategyId, mode, signal, resolution (R on the premium plane, ₹ after friction).
- **Recommendation**: source (RULES/PA/AI), payload, resolution.
- **AiAdviceLog**: promptVersion, model, inputHash, prompt URI (object storage), response, parsed advice, cost, latency.

## 4.4 Ledger (App)

Port the legacy entities nearly as-is (PRD §6): `SipPosition`, `SipTransaction`, `FundamentalSnapshot`, `ExitTriggerLog`, `FilledTemplate`, `TradingCorpus` (+ **xmin concurrency token**), `TradeSetup`, `TradePosition`, `TradeJournalEntry`, `EventCalendarEntry`, `LedgerTransfer`, `WallAuditEntry`, `AsmListEntry`. New entities: `SectorScan`, `SectorScanRow`, `ScoreHistory`, `ScanSchedule` (moved from JSON files into the DB).

## 4.5 Shared

- **JournalEntry** (options journal, legacy fields), **PriceAlert**, **ChartPreference**, **Setting** (key, JSON value, version, changedBy, changedAt), **AuditEvent** (cannot be altered), **OutboxMessage**, **User**.
