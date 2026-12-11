# 4. Module map and rebuild disposition
| # | Module | Source location (main) | Maturity today | Disposition |
|---|---|---|---|---|
| M1 | Broker auth and session | `KiteAuthManager`, `KiteAutoLoginService`, `App.xaml.cs` | Works. The auto-login is risky | CORE (manual OAuth). Auto-TOTP is DROP or [GAP] |
| M2 | Market-data streaming and instruments | `KiteStreamService.*` (5 partials), `InstrumentTokenResolver` | Works. Has threading races (audit #10) | CORE, PORT+FIX |
| M3 | Composite trend engine | `TrendEngine`, `SignalConfidenceCalculator`, `ParticipantService` | Works. Calibration questioned | CORE, PORT+FIX |
| M4 | Options analytics | `KiteStreamService.Metrics/OrderFlow`, `OptionMath`, VM features | Works | CORE |
| M5 | Price-action engine | `PriceActionService.*` (10 partials, about 5.7k lines) | Works, very broad | CORE subset + DEFER the rest |
| M6 | Structure and MTF cascade | `Services/Structure/*`, `MainViewModel.Mtf` | Shadow (`Mtf:Enforce=false`) | CORE (as a gate, enforced) |
| M7 | Signal engine (rules, PA, non-directional, NO_TRADE, exits) | `MainViewModel` (EvaluateTradeSignals, RunValidationGate, ResolveSignalDirection), `Voting/*`, `Regime/*`, `EntryCooldownTracker` | Works, with fail-open gates | CORE, PORT+FIX |
| M8 | Specialised strategies: CRT/FVG, HeroZero, Reversal, Kell, Absorption/CVD, TPO/AVWAP/POC | `Services/Crt`, `HeroZero`, `Tpo`, `ReversalDetectorService`, … | Experimental / shadow / known-broken paths | DEFER (behind the plug-in contract) |
| M9 | Orders, trade book, risk management | `MainViewModel` (ExecuteOrder, MonitorStopLossAndTarget, CheckKillSwitch…), `RiskConfig` | Works. Places **real** orders | CORE |
| M10 | Dashboard UI | `MainWindow.xaml` TAB 1 | Very dense | CORE (redesigned) |
| M11 | Chart workspace | `MainViewModel.Chart`, `ChartPanel`, `ChartIndicators`, `VolumeProfileStore` | Works | CORE |
| M12 | Pre-market intelligence | `PreMarketScorer`, `Phase4Logic`, `PreMarketBriefService`, `PreMarketShadowStore`, `GlobalCuesService`, `FiiFlowsHistoryStore` | Works | CORE (v1.1) |
| M13 | AI advisor (Claude) | `AiAdvisorService`, `AiPerformanceTracker`, `Prompts/*.md` | Works | CORE (optional feature flag) |
| M14 | Alerts and reports | `TradeAlertService`, `DailySummaryReporter`, PA/Pivot snapshot | Works. Swallows failures | CORE, PORT+FIX |
| M15 | Options journal | `JournalViewModel`, `KiteJournalImporter`, `JournalEntry` | Works | CORE |
| M16 | Trade history, recommendations and analytics | Trade History tab, `TradeAnalyticsService`, `FactorAttributionAnalyzer`, `EnsembleAgreementAnalyzer`, `TradeFeedback` | Works | CORE (history) / DEFER (analyzers) |
| M17 | Backtesting (options) | `BacktestEngine`, `HistoricalBacktestService`, `VolumeSignalBacktest`, `BacktestViewModel` | Diverges from live (audit) | PORT+FIX, built on the same engine as live |
| M18 | Equity: SIP-Worthy | `Services/Equity/*` (SIP, screener, sector scan, schedules) | Works, cleanest module | CORE for the Equity track |
| M19 | Equity: Trade Setups | `TradeService`, `ScannerService`, `ScannerEvaluator`, `TradingCorpusService` | Works. Ledger races | CORE for the Equity track, PORT+FIX |
| M20 | Equity walls: ledger, ASM, journals, audit | `EquityWallEnforcer`, `LedgerTransferService`, `NseAsmGsmFetcher`, `AnnualJournalService` | Works. No transactions | CORE for the Equity track, PORT+FIX |
| M21 | Persistence, logging, export | EF Core/SQL Server, ~20 file stores, JSONL sinks, Excel loggers | Fragile (non-atomic writes) | CORE (redesigned) |
| M22 | Settings, help, side panels | `appsettings.json`, Help/Logs/Risk/History panels | Works | CORE |
