# 12. Do-not-port list (known defects on `master`)
From `docs/AUDIT_REPORT.md` [D], with my spot checks [C] where noted. The web design must make these impossible, not just fix them:

1. Emission paths that bypass shared gates (CRT, Hero/Zero never call MTF / cooldown / reversal block).
2. ReversalEntry live by default, contradicting the documented opt-in [C: `RiskConfig.cs:164-166`].
3. Hard-coded Hero/Zero thesis-break buffer 0.15% [C: `MainViewModel.HeroZero.cs:38`].
4. No clock abstraction; state leaking across days; cold-start σ contamination (the 2026-05-22 incident) [C: no `IClock` in the codebase].
5. Fail-open validation gates; 8-vs-9 gate count; three divergent gate implementations.
6. Non-atomic file writes in 8 stores; ledger moves without transactions; no rowversion.
7. Declared-but-unread CRT gates; dead W/M and RangeExpansion paths.
8. Tick-thread races on candle lists and VWAP accumulators.
9. Backtest using null PCR, spot-plane R, zero friction, about 22% missing corpus.
10. Hard-coded absolute paths (`D:\GitHub\…`, `C:\TradingData\…`) in 12+ places [C: `appsettings.json` Storage, AI/Excel loggers].
11. Telegram failures swallowed; dedup key stamped before the DB commit.
12. Doc drift: 5-min vs 30-s cadence, factor counts, "GIFT Nifty" = NIFTY spot [C].
13. Config keys that do nothing (`Trading:AutoTrade`; PCR thresholds declared but not read per audit) [C for AutoTrade].
