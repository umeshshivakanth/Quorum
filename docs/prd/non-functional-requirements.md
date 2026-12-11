# 8. Non-functional requirements
**Performance and latency**
- NFR-PERF-1 Tick to UI ≤1 s p95 for LTP and the live candle; engine cycle result to UI ≤2 s p95.
- NFR-PERF-2 Engine cycle completes in under 3 s p95 for one index (ALL mode: three indices) at a 30-s cadence.
- NFR-PERF-3 The chart renders a day of 1-min candles with overlays at 60 fps on a mid-range laptop; history paging under 1 s.

**Determinism and correctness** (the audit's core lesson)
- NFR-DET-1 All time comes from an injected clock. No wall-clock reads in engine code.
- NFR-DET-2 The same fixture replayed twice produces bit-identical factor scores, signals and JSONL.
- NFR-DET-3 All session state resets at the IST session boundary. Warm-up gates fail closed.
- NFR-DET-4 One implementation of each gate and strategy, shared by live, backtest and tests (parity tests required).
- NFR-DET-5 Missing evidence is ABSTAIN, never PASS.

**Reliability**
- NFR-REL-1 The engine survives WebSocket drops with reconnect and resubscribe, and shows a degraded-data state. No crashes from tick-thread races (single-writer or actor model for session state).
- NFR-REL-2 Every persisted write is atomic. Financial ledger operations are transactional with optimistic concurrency.
- NFR-REL-3 Mid-session restart restores positions, reversal-watch state, accumulators and EMA seeds (audit #29), or clearly marks the session "cold".
- NFR-REL-4 Phase 1 (local Docker): best effort; the health page records gaps (sleep, restarts, feed loss). Phase 2 (cloud): availability during 09:00–15:45 IST on trading days ≥99.5%. Outside hours, best effort in both phases.
- NFR-REL-5 Daily backups of the DB and time-series store. Restore tested.

**Security**
- NFR-SEC-1 Secrets only in a secret manager or encrypted env. Never in the repo, logs or prompts. Secret scanning in CI.
- NFR-SEC-2 App login with 2FA. Session timeout. CSRF/XSS protections. All order endpoints require a fresh confirmation.
- NFR-SEC-3 The broker access token is encrypted at rest and scoped to the user.
- NFR-SEC-4 An audit log for orders, risk-setting changes, kill-switch resets and wall overrides, which cannot be altered.

**Compliance**
- NFR-COMP-1 Order placement follows broker and SEBI retail-algo requirements in force (static IP, algo tagging, order-rate limits). [GAP: confirm with Zerodha]
- NFR-COMP-2 Data-source licensing reviewed before any multi-user exposure.
- NFR-COMP-3 If multi-user, advisory and research disclaimers and registration review (out of scope until Q1 is answered).

**Observability**
- NFR-OBS-1 Structured logs, metrics (tick lag, cycle time, emissions, suppressions by reason, alert delivery), traces for order flow.
- NFR-OBS-2 Versioned JSONL / Parquet research exports.

**Usability and accessibility**
- NFR-UX-1 Dark theme by default (trading desk), colour-blind-safe bull/bear encoding (not red/green only), keyboard shortcuts for order actions with confirmation.
- NFR-UX-2 Desktop-first (≥1440 px, multi-monitor friendly). A read-only mobile view for signals, positions and alerts.
- NFR-UX-3 Every number shows its staleness (age) when older than its expected cadence.

**Maintainability**
- NFR-MNT-1 No class above about 1,000 lines. Engine modules are pure and testable. Keep or port the 1,558-test suite's scenarios as parity fixtures.
- NFR-MNT-2 Times in IST for display, stored in UTC.
