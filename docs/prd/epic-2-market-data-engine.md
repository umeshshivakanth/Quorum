# Epic 2 — Market data engine

**Goal:** a stateful engine that streams live data, builds candles across timeframes, manages session lifecycle (seed, warm-up, day reset), records what it saw, and can replay a recorded day through the same code. After this epic the engine runs all day and its state can be inspected through gRPC and the health page.

## Story 2.1 — Market feed: tick ingest and reconnect

As the engine, I want a resilient Kite WebSocket feed, so that ticks reach the session actors even after network blips (FR-MD-3, NFR-REL-1).

**Acceptance criteria**
1. `IMarketFeed` has a `KiteMarketFeed` implementation that connects with the current token, subscribes the requested instruments in the right mode (full for futures and the chain, LTP or quote for the rest), and publishes typed ticks.
2. Reconnect uses exponential backoff with jitter. All subscriptions are restored after reconnect. Tick gaps longer than 5 s during market hours are recorded as feed-gap events.
3. Ticks are routed to the mailbox of the owning `SessionActor`. The feed thread never touches session state.
4. Metrics: ticks/s per class, feed lag (exchange timestamp vs receive time), reconnect count.
5. Integration test with a fake WebSocket server: disconnect mid-stream, then verify resubscription and no duplicate delivery.

## Story 2.2 — Session actor and options-chain window

As the engine, I want one single-writer actor per underlying that owns the chain window, so that all state changes are serialised and races are impossible (architecture §2.5, FR-MD-3/4).

**Acceptance criteria**
1. `SessionActor` processes `Tick`, `CycleTimer`, `SlotBoundary`, `Command` and `DayBoundary` messages from a bounded channel, one at a time.
2. The chain window is ATM ± `StrikesAroundATM` at the nearest expiry. It re-centres when spot moves more than 2 strikes from the window centre, then subscribes and unsubscribes the difference.
3. Option tokens for held positions outside the window are subscribed and kept until the position closes.
4. Mailbox depth and handler latency are exported as metrics. If the mailbox exceeds its bound, ticks for the same instrument are coalesced (latest wins); commands are never dropped.
5. Unit tests drive the actor with a `ManualClock` and a scripted tick sequence, and assert its state.

## Story 2.3 — Candle builder and multi-timeframe aggregation

As the engine, I want candles at 1m, 5m, 15m, 1h and 1d built from ticks, so that every analytic uses the same bars (FR-PA-1).

**Acceptance criteria**
1. 1-minute candles are built from index ticks. Volume comes from the near-month future (indices have no volume). Higher timeframes roll up from 1m, aligned to 09:15 IST session boundaries.
2. A bar closes on the first tick after its end time or on the `SlotBoundary` timer, whichever comes first, so a quiet market still closes bars.
3. Each timeframe keeps a ring buffer with configurable depth. Bar-close events are emitted for downstream calculators.
4. Golden tests: feeding a recorded tick day produces the same 5m bars as Kite historical data within one tick of tolerance on OHLC, and the volume matches the futures volume.

## Story 2.4 — Session lifecycle: seed, warm-up and day reset

As the trader, I want the engine to refuse to emit anything until it has enough history, and to start each day clean, so that cold starts and stale state can't produce false signals (FR-MD-10/11, FR-SIG-19, audit #4 and #9).

**Acceptance criteria**
1. On start and after `UpdateBrokerSession`, the actor seeds today's elapsed 1m candles and the last `HistorySessionsOnStartup` sessions from Kite historical data before it reports `READY`.
2. `WarmupRegistry`: every stateful component declares its requirement (bars, minutes since open, samples). Engine status shows `SEEDING → WARMING → READY`, with per-component detail.
3. Every stateful component implements `IResettable.ResetForNewSession()`. `DayBoundary` resets all of them. A test asserts that every type implementing a stateful marker interface also implements `IResettable`.
4. Restored display state (last snapshot) is marked as such and is never used as input to calculations.
5. Test: starting the engine at 13:17 IST (the 2026-05-22 cold-start scenario) yields no READY status until the warm-up requirements are met.

## Story 2.5 — Recorder and replay feed

As the researcher, I want everything the engine sees recorded, and the ability to replay a day through the same actor, so that live and backtest can never drift apart (FR-MD-9, NFR-DET-2).

**Acceptance criteria**
1. Raw ticks are buffered and written per underlying per day to Parquet in object storage (MinIO locally). Candles go to `market.candle`.
2. `ParquetReplayFeed` + `BarTimeClock` implement `IMarketFeed` and `IClock`. `ReplayHost` builds the same `SessionActor` used live.
3. Determinism test: replaying the same day twice yields an identical hash of all candles and actor-state snapshots.
4. Replay runs faster than real time (target ≥50× for a full day on the owner's machine) and can be paused or stepped in tests.
5. CLI: `Quorum.Engine.Host --feed Replay --day YYYY-MM-DD --underlying NIFTY`.

## Story 2.6 — ALL mode and index switching

As the trader, I want to watch all three indices at once and switch focus quickly, so that I don't miss a move in BANKNIFTY while focused on NIFTY (FR-MD-1).

**Acceptance criteria**
1. The Engine runs one actor per enabled underlying (NIFTY, BANKNIFTY, SENSEX). The gRPC `SetActiveIndex` changes only which one is in focus for the UI; all keep running.
2. In ALL mode the chain window per underlying uses the reduced size recommended by Story 0.2, so the total stays under the WebSocket cap.
3. INDIA VIX and the 8 sector indices are shared feeds available to every actor.
4. The NIFTY/BANKNIFTY correlation inputs (% change vs prior close) are available to the analytics layer (FR-MD-6).

## Story 2.7 — Recorded-day importer from the legacy corpus

As the researcher, I want a curated set of legacy fixture days converted to Quorum's replay format, so that replay, parity and regression tests have real data from day one (moved from Epic 13).

**Acceptance criteria**
1. `tools/legacy-import` reads the legacy `HistoricalFixtures/<Index>/<yyyy>/<MMM>/` day files (read-only; the legacy repo is not modified).
2. Before import it **validates** the corpus and reports: the `Sept`/`Sep` folder inconsistency, `TICKS_*` files mixed with candle files, empty or stub files, and missing trading days per the calendar.
3. It imports a curated list (at least 20 days, including the 2026-05-22 cold-start day and a mix of trend, range and expiry days) into Parquet in the replay format, plus `market.candle` rows.
4. The import is idempotent (re-running changes nothing) and writes a manifest with checksums.
5. The validation report is committed to `docs/data/legacy-corpus-report.md`.
