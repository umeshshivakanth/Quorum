# 5. Functional requirements
Numbering: `FR-<MODULE>-<n>`. Every FR is written for the web app. "Source:" notes describe today's behaviour.

## 5.1 M1 — Broker authentication and session

- **FR-AUTH-1** [C] The system shall authenticate to Kite Connect with the OAuth redirect flow (login URL, then `request_token` on the redirect, then `access_token` via `GenerateSession` with the API secret). Source: `KiteAuthManager` uses a localhost redirect `http://127.0.0.1:8000/auth/callback`.
- **FR-AUTH-2** [C] The system shall cache the access token for the trading day and reuse it across restarts. Source: persisted to `%APPDATA%\OptionsTrendDesk\kite_auth.json` [D].
- **FR-AUTH-3** [C] When the token is missing or expired, the system shall stop the engine with a clear "re-login required" state instead of computing on zero data. Source: the engine skips with a status-bar message telling the user to clear the token in `appsettings.json` and restart. The web version must offer an in-app re-login button.
- **FR-AUTH-4** [C → GAP] Source supports `LoginMode=Auto`: a headless TOTP login that posts the user id, password and TOTP to `kite.zerodha.com/api/login` and `/api/twofa`. **Decided (Q2): dropped.** Quorum never stores the broker password or TOTP secret.
- **FR-AUTH-5** [I] The web app shall have its own user authentication (at least single-user login with 2FA) that is separate from the broker session. The desktop app has none, because the OS login is the boundary.
- **FR-AUTH-6** [C] On startup the system shall also pull today's broker positions, so trades made outside the app appear in the Trade Book. It then re-syncs every 60 s during market hours (`_brokerSyncTimer`).

## 5.2 M2 — Market data, instruments and sessions

- **FR-MD-1** [C] Supported underlyings: **NIFTY 50, NIFTY BANK (BANKNIFTY), SENSEX (BSE)**, plus **INDIA VIX** as a feed, and an **ALL** mode that streams all three and lets the user flip between them (`ActivateAllModeAsync`). Default index comes from `Market:DefaultIndex`.
- **FR-MD-2** [C] Instrument tokens shall be resolved from the Kite instruments dump (NSE, NFO, BSE, BFO), not hard-coded. The resolver applies a trading-symbol whitelist for SENSEX/BANKEX on BSE.
- **FR-MD-3** [C] For the selected index the system shall subscribe to: the index spot, the near-month **future** (full mode with depth), and an **options chain of ATM ± `Engine:StrikesAroundATM` (15) strikes** at `Engine:StrikeStep` (50 for NIFTY; per-index steps via `GetStrikeStepForIndex`) for the **nearest expiry**. It rebuilds the chain when spot drifts or the index changes.
- **FR-MD-4** [C] Extra option tokens for held positions outside the chain window shall be subscribed on demand and unsubscribed when the position closes (`_extraSubscribedTokens`).
- **FR-MD-5** [C] Sector breadth: the system shall quote the sector indices in `Universe:Sectors` (8 NSE sector indices) to compute breadth.
- **FR-MD-6** [C] Correlation pair: track NIFTY and BANKNIFTY % change versus the prior close, and classify the spread as DIVERGING (>0.5%), CONVERGING (<0.2%) or NORMAL.
- **FR-MD-7** [C] A 30-second tick-sample ring buffer (10-minute window) shall feed a `MarketWindow` (ATM CE/PE LTP series, etc.) used by price action.
- **FR-MD-8** [C] Session calendar: market hours 09:15–15:30 IST; pre-open; per-index expiry-day detection (weekly expiry differs by index); last-weekday-of-month logic. **[GAP]** Exchange holidays are not modelled from an authoritative calendar. Expiry weekdays have changed several times under SEBI/NSE rules, so the web version needs a maintained holiday and expiry calendar.
- **FR-MD-9** [C] Persist tick samples and trend rows to daily fixture files (`HistoricalFixtures/<Index>/<yyyy>/<MMM>/…json`, `TICKS_*.json`) for replay. Source writes them every 30 s from the stream thread.
- **FR-MD-10** [C] Restore the last market state on startup (`last_market_state.json`, `pa_state.json`), so the UI is populated before the first tick. **[FIX]** The audit shows this contaminates the next session (yesterday's EMA carried into today). The restore must be display-only and must never seed signal state.
- **FR-MD-11** [C] On startup, seed today's elapsed candles and the last N sessions from Kite historical data before signals are allowed (`SeedChartHistoryAsync`). **[FIX]** The engine must not emit until the seed completes (audit critical #9).

## 5.3 M3 — Composite trend engine

The core "is the market bullish or bearish right now" number. Cadence: **every 30 s** [C], during market hours only.

- **FR-TE-1** [C] Compute factor scores, each in −2..+2:
  | Factor | How (source) |
  |---|---|
  | Momentum | 3-minute rolling spot change (time-decayed). Dead zone 0.05%; ±0.15% maps to ±2. Falls back to tick-to-tick when the buffer is under 3 samples or 10 s |
  | OI/PCR | Futures OI change × price direction → long build-up (+, up to 2) / short build-up (−) / short covering (+, up to 1) / long unwinding (−, up to 1), with denominators 0.15% and 0.30%. Roll dampening caps OI jumps above 20%. Plus PCR: `clamp((PCR−1)×5, −1, 1)`. Summed and clamped ±2 |
  | VWAP | Spot versus session VWAP, fixed-% trend score (`GetVwapScore`). A separate σ-normalised "stretch" score is computed but is **not** in the composite |
  | Breadth | Advance/decline across the sector indices |
  | IV Skew | ATM put IV minus call IV |
  | Participants (FII/DII) | Daily FII/DII net from the NSE API; Strong ±500 Cr, Mild ±200 Cr |
  | Depth | Futures order-book imbalance plus a velocity bonus (leading). Treated as 0 when stale |
  | OI-flow ROC | Rate of change of net CE/PE OI flow, scale 500,000 |
- **FR-TE-2** [C] Composite = 100 × Σ wᵢ·(scoreᵢ/2), giving a range of −100..+100. **Effective weights** (default config): Momentum ≈15.4%, OI/PCR ≈19.4%, VWAP ≈13.8%, Breadth ≈10.0%, IV skew ≈9.2%, FII/DII ≈9.2%, Depth 15%, OI-flow ROC 8%. These come from config weights × hard-coded multipliers × a rebalance factor. **[FIX]** Make the effective weights explicit config that sums to 1. Today `appsettings` lists weights that sum to 1.23 and are silently rescaled.
- **FR-TE-3** [C] Smooth the composite with an EMA (period `Engine:CompositeEmaPeriod`=10). Labels: ≥+40 Strong Bullish, ≥+10 Bullish, ≤−10 Bearish, ≤−40 Strong Bearish, otherwise Neutral. **[FIX]** Reset the EMA at session start.
- **FR-TE-4** [C] Signal confidence 0–100 = factor agreement (50%, abstentions dilute it) + magnitude (30%) + tick freshness (20%). +10 when MTF is aligned. Then adjusted by the PA, relative-strength, feedback-loop and methodology-vote adjustments. Colour bands ≥75 / ≥50 / ≥25. **[FIX]** The audit notes that agreement excludes the three heaviest factors.
- **FR-TE-5** [C] Gamma risk assessment from net GEX, ATM distance and ATM IV change: **Stable / Watch / Risk**.
- **FR-TE-6** [C] Market regime classification (TRENDING_UP/DOWN, RANGE, CHOPPY, etc.) with hysteresis: hold 2 bars unless an extreme composite forces the flip (`RegimeClassifier`, `RegimeHysteresisTracker`). Track regime persistence time.
- **FR-TE-7** [C] Generate a plain-language **recommendation**: bias, regime and a trade note with suggested short and long strikes.
- **FR-TE-8** [C] Keep a rolling composite history (last 200 points) and a 60-point chart series.
- **FR-TE-9** [C] "Established direction" state machine (5 voters, threshold ±3, cooldowns) shown on the dashboard (`ResolveSignalDirection`).
- **FR-TE-10** [C] Multi-timeframe composite badges (1m/5m/15m-style agreement: ALIGNED, MIXED and so on) (`UpdateMultiTimeframe`).

## 5.4 M4 — Options analytics

All [C], computed each engine cycle unless noted:

- **FR-OA-1** PCR (from the 5-min OI snapshot), PCR trend, **Max Pain** strike and the delta of spot from Max Pain.
- **FR-OA-2** Per-strike CE OI, PE OI and GEX table, with the ATM highlighted. Charts: OI by strike (CE vs PE), gamma by strike, per-strike gamma heatmap.
- **FR-OA-3** **Change in OI** table and chart around ATM, with an OI net-signal banner and an OI interpretation (fresh longs, short covering, …).
- **FR-OA-4** **OI walls**: top OI strikes become support and resistance. Shown as levels on the chart.
- **FR-OA-5** **Price–OI divergence** detection (type, description, colour).
- **FR-OA-6** **IV percentile rank** of ATM IV with a regime label.
- **FR-OA-7** **Order-flow imbalance** for CE and PE (status and colour), from the OI/LTP diff against the previous 5-min slice.
- **FR-OA-8** **Volume surge** detection (level, ratio).
- **FR-OA-9** **Expected move** gauge from the ATM straddle: expected range, % of range used, actual versus expected.
- **FR-OA-10** **Pin risk** on expiry day (near Max Pain / high-OI strike).
- **FR-OA-11** **Relative strength** NIFTY versus BANKNIFTY: leader, RS score, verdict, confidence adjustment.
- **FR-OA-12** **Position Greeks** dashboard: per-position and portfolio delta, gamma, theta and vega via Black-Scholes (`OptionMath`, own erf approximation), with theta-burn and vega-crush warnings (`RiskManagement:Greeks`).
- **FR-OA-13** **Sideways prediction** (volatility contraction).
- **FR-OA-14** Natenberg metrics: smile, vol crush, skew, theta acceleration.
- **FR-OA-15** Write a 5-min OI snapshot row (timestamp, index, spot, put OI, call OI, PCR) used by the OI/PCR factor. **[FIX]** In the web version this belongs in the time-series store, not a CSV the engine re-reads every cycle. Today the CSV path is absolute (`D:\…`) and there is a staleness check at startup.

## 5.5 M5 — Price-action engine

Builds 5-min candles from ticks and aggregates them to 15m, 1H, Daily, Weekly and Monthly. It runs a stack of methodology detectors. All [C] unless marked.

| FR | Feature | Detail |
|---|---|---|
| FR-PA-1 | Candle builder | 5m from ticks; 15m/1H/Daily roll-ups; daily history seeded from Kite |
| FR-PA-2 | Al Brooks | Bar classification, body strength, barb wire, failed breakout (with TTL), pullbacks, second entry, inside-inside, follow-through, measured move, three-push wedge, signal/entry bar |
| FR-PA-3 | Nison candlesticks (Layer 1) | Reversal and continuation patterns |
| FR-PA-4 | S/R and prior-day levels (Layer 2) | PDH/PDL/PDC, pivots (classic, Camarilla H3/H4/L3/L4), confluence and key-level alerts |
| FR-PA-5 | NR4/NR7 and gaps (Layer 3) | Range compression, gap up/down |
| FR-PA-6 | Divergence (Layer 4) | Regular and hidden divergence |
| FR-PA-7 | Elder | EMA trend, Impulse system, MACD (with divergence alert), Elder-Ray, Force Index |
| FR-PA-8 | Coulling VPA / Wyckoff | VPA pattern, volume confirmation, effort-vs-result, volume gate, relative volume, Wyckoff phase (accumulation / distribution / markup / markdown), smart-money flag |
| FR-PA-9 | Connors | RSI(2) (Wilder), cumulative RSI, VIX stretch, Double 7s, Bollinger %b. Needs 20 bars of warm-up |
| FR-PA-10 | Session | Opening range 09:15–09:45, session phases (PRE_MARKET → OPENING_RANGE → TREND_SETUP → CORE → MIDDAY_CHOP → TREND_RESOLVE → CLOSE_OUT → CLOSED), phase confidence adjustment |
| FR-PA-11 | Daily patterns and regime (Tier C) | Daily regime, triple top/bottom, weekly/monthly patterns |
| FR-PA-12 | Oliver Kell (Tier B) | 10/20 EMA stack, crossback and other entries, exit triggers. **DEFER**: the audit says it has no downstream pipeline, even though the UI shows entry and stop |
| FR-PA-13 | PA bias and veto | Overall PA bias and a confidence adjustment that can veto or boost composite signals |
| FR-PA-14 | Trendlines and sweeps | Trendline fit plus sweep detection across Day > H1 > M15 > M5, feeding a "Trendline Sweep" setup |
| FR-PA-15 | Chart patterns and sequences | [I] Present in the code (`DetectChartPatterns`). Details not enumerated |

**[GAP]** This is about 15 methodologies voting into one engine. Nothing in the repo shows which of them carry predictive weight; `FactorAttributionAnalyzer` exists to find out. Recommendation for v1: port the data primitives (candles, levels, indicators) as a library, but put only the 4 voters already extracted into the `Voting/` panel (Brooks, Coulling, Natenberg, Connors) on the signal path. Everything else is display-only until attribution data justifies it.

## 5.6 M6 — Market structure and MTF cascade

- **FR-MTF-1** [C] N-bar fractal swing detection per timeframe (D, 1H, 15M, 5M). Structure classification HH+HL = Uptrend, LH+LL = Downtrend, otherwise Range or Unclear.
- **FR-MTF-2** [C] Cascade evaluator: a directional entry requires Daily, 1H and 15M to agree. Range or Unclear on any of them blocks. Shows per-TF chips, aggregate verdict, agreement %, a details panel and per-day gate counters (allowed or blocked).
- **FR-MTF-3** [C] HTF level pool (daily swings ≤20, 1H swings ≤10, daily pivots, PDH/PDL/PDC, today's POC/VAH/VAL) used for: **T1/T2 spot targets** with minimum separation (`TargetResolver`), **liquidity-aware stop** just beyond the nearest pool (`LiquidityStopResolver`), and **liquidity-pool clusters** above and below spot.
- **FR-MTF-4** [C → FIX] Config `Mtf:Enforce` (default **false**, shadow). The web version shall enforce by default (audit #1), with a visible "shadow" toggle that is logged.

## 5.7 M7 — Signal engine

- **FR-SIG-1** [C] Signal model fields: id, type (ENTRY / EXIT / NO_TRADE / HERO-ZERO stages), source (RULES, PA, CRT, REVERSAL_LONG, AI, MANUAL, KITE_AUTO), direction, strike, price range, confidence, reason, status, entry/target/SL, entry composite and factor snapshot, exit time/reason/price, P&L, recommended strategy and legs, invalidation level and source, validation-gate summary, HTF targets T1/T2 with source, MTF cascade snapshot, CRT context, emitted / invalidated timestamps.
- **FR-SIG-2** [C] **Rules signals** (`EvaluateTradeSignals`): when the composite is strong and direction is established, run the **validation gate**, then emit BUY CE (bullish) or BUY PE (bearish) at a chosen strike with premium-based SL/target.
- **FR-SIG-3** [C] **Validation gate**. Gates: (1) |composite| ≥25 (≥30 on expiry); (2) ≥3 of the factors agree; (3) OI flow confirms; (4) VWAP band position confirms; (5) MTF aligned; (6) no contrary price-OI divergence; (7) not within 0.6% of an opposing OI wall; (8) gamma ≠ Risk; (9) VIX not ≥ red threshold and no intraday spike. Required passes: 5 when trending, 6 otherwise, +1 on expiry day, +2 on a choppy day. **[FIX]**: missing evidence currently counts as PASS (fail-open). The UI says "/8" while the logic uses 9. The wall threshold is 0.6% in the gate and 0.3% elsewhere. The web version shall use PASS / FAIL / ABSTAIN, one implementation shared with backtest, and a minimum of 2 positive confirmations.
- **FR-SIG-4** [C] **PA-sourced signals** (`EvaluatePaSignal`): fire on PA setups that the composite would miss.
- **FR-SIG-5** [C] **Non-directional signals** for range-bound markets: straddle, strangle, iron condor and so on (`EvaluateNonDirectionalSignal`, `StrategyType`: NakedCE/PE, Straddle, Strangle, Short Straddle/Strangle, Iron Condor, Bull Call / Bear Put spreads, Protected CE/PE).
- **FR-SIG-6** [C] **NO_TRADE** signal when conditions conflict (`EvaluateNoTradeCondition`), shown with its reason.
- **FR-SIG-7** [C] **Methodology votes** panel (Brooks / Coulling / Natenberg / Connors) with a tally and a confidence adjustment.
- **FR-SIG-8** [C] **Precision strategy exits** (`PrecisionStrategy` config): target +25%, SL −22%, breakeven trigger +6%, trailing breakeven (activates at +15%, gives back 50%), max hold 75 min, signal streak 3 candles, trend persistence 85% over 6 cycles, skip choppy opening. **[FIX]**: breakeven peak tracking must use the held strike, not the rolling ATM (audit #20). Target and SL must anchor to the same entry price (audit #21).
- **FR-SIG-9** [C] **Auto-invalidation** of stale or reversed signals (`InvalidateStaleSignals`), including spot-level thesis-break via `InvalidationLevel`.
- **FR-SIG-10** [C] **Entry cooldown** per direction: no pyramiding on the same side within a window (`EntryCooldownTracker`, 20 min). Applies to every emission source (**[FIX]**: today only the rules path uses it).
- **FR-SIG-11** [C] **Optimal-filters toggle** on the signals panel [I: a stricter filter set chosen from backtests].
- **FR-SIG-12** [C] **Position size** suggestion from capital, risk % and SL (`CalculatePositionSize[FromSl]`).
- **FR-SIG-13** [C] **Trade-outcome feedback loop**: record each closed signal's outcome with its entry conditions, compute per-condition win rates and adjust future confidence (`MainViewModel.TradeFeedback`). Persisted to `trade_outcomes.json`.
- **FR-SIG-14** [C] **Recommendation ledger**: every RULES, PA and AI recommendation is recorded and resolved against later price (`OnOutcomeTimerTick`, every minute). Feeds the AI accuracy badge and Trade History.
- **FR-SIG-15** [C] **Reversal Watch**: when ≥3 of 8 reversal votes align (near level, reversal candle, absorption at extreme, VWAP stretch ≥2σ, composite trajectory, depth, …), with suppressions (HTF Wyckoff gate, MACD-divergence gate, composite gate), show a REVERSAL WATCH banner, hard-block contrarian entries for 30 min, and send Telegram (15-min cooldown). **DEFER the live ReversalEntry** (counter-trend BUY CE/PE). Ship it in shadow mode only (audit #2).
- **FR-SIG-16** [C] Section verdict chips: BULL / BEAR / NEUTRAL on each dashboard panel header.
- **FR-SIG-17** [C] Signal details text panel and a 5-min "PA + Pivot snapshot" (HTML for Telegram, JSONL record).
- **FR-SIG-18** [NEW, from audit #1] **Single gated emission service**: every signal from any source passes MTF → ReversalWatch block → entry cooldown → time-of-day / event / expiry gate → warm-up gate → dedup. Suppressions are logged with a reason code.
- **FR-SIG-19** [NEW, from audit #4/#9] Warm-up and day-reset: the engine declares each detector's warm-up requirement. Emission is blocked until all are met. All session state resets at the IST day boundary.
- **FR-SIG-20** [NEW] **Strategy plug-in contract**: a strategy receives a read-only session snapshot (candles, factors, structure, options chain) and returns candidate signals. It never sends alerts or places orders directly. It can be marked `shadow` or `live`, and it gets its own outcome ledger for free. M8 strategies are implemented against this contract.

## 5.8 M8 — Specialised strategy engines (DEFER, documented for completeness)

- **FR-CRT-1..6** [C] **CRT / FVG**: detect Classic3 and InsideBar CRT setups on 1H and Daily (a RangeExpansion variant exists). Sweep detection (BSL/SSL), follow-stage confirmation, **Four Rules** scoring (trend with CHoCH exception; BOS/CHoCH at external structure; premium/discount; unmitigated FVG or LTF MSS), entry-zone priority, stop and target. Chart overlays for CRT ranges and historical FVGs. Signal log in SQL (`CrtSignalLog`). Outcome resolution to an R-multiple. **Auto-tuner** chooses the swing-window N per instrument/TF using bootstrap confidence intervals (`CrtTuningState`). Known broken: Weekly/Monthly and RangeExpansion can never emit, 4 documented hard gates are never read, and the dedup key is stamped before the DB commit (audit #8, #18). The auto-tuner is tuned against an unreliable backtest (audit #11).
- **FR-HZ-1..6** [C] **Hero/Zero** (expiry-day 0DTE): **TripleGreen** rubric at 09:45 (Catalyst 25 / Micro 25 / Vol 20 / Movement 30; threshold about 65). Tiers "Zero" and "Hero" with premium caps. Emits CE/PE at an offset from ATM. **Live exit cascade**: T0 +25% scale-out, T1 +50% (arms the trailing runner), T2 +100%, 90-min time-stop, hard stop, thesis break, EOD flush. Daily OHLC history store. Synthetic Black-Scholes pricer plus realised-vol backtester with reports. Known broken: no per-day latch (possible repeated emissions), the hard-coded 0.15% thesis-break buffer is the worst-tested value, and the backtest-only IV-ceiling and stress-drawdown breakers are absent live (audit #3, #5, #13).
- **FR-TPO-1..4** [C] **TPO strategies (paper only)**: anchored TPO-VWAP with ±kσ bands, AVWAP-reclaim detector, POC-reversion against yesterday's TPO profile, Kaufman efficiency-ratio regime gate. Dual ledgers (gate on / off) in `HistoricalFixtures/PaperTrades/*.json`. Backtest engine and stats. Futures-volume backfill service.
- **FR-AB-1..2** [C] **Absorption** (volume spike in a tight range) and **CVD divergence** detectors with chart markers and Telegram. Audit says the theory and implementation need rework (#24).
- **FR-ENS-1** [C] End-of-day **ensemble agreement** and **factor attribution** analyzers.

## 5.9 M9 — Orders, trade book and risk management

- **FR-ORD-1** [C] Manual order tickets: BUY CE / BUY PE / SELL CE / SELL PE at a chosen strike. A **confirmation overlay** appears before anything is sent. Orders are **MARKET, DAY** on NFO with product `Trading:Product` (MIS) and variety from config. Quantity is `Trading:Quantity` (default 50). **[GAP]** Lot size per index and per contract revision must come from the instruments dump. A hard-coded 50 is wrong for some indices and contract revisions.
- **FR-ORD-2** [C] Multi-leg strategy execution (straddle, strangle, from-ATM templates), placing each leg as a market order (`ExecuteStrategy`). **[GAP]** There is no basket/atomic handling. A partial fill leaves a naked leg.
- **FR-ORD-3** [C] Pre-trade guards (each toggleable): time rules (no trades 09:15–09:30; reduced confidence 09:30–10:00, −15; theta-acceleration window 14:30–15:00; no new entries 15:00–15:30); kill switch; VIX guard (red ≥25 blocks, yellow ≥20 halves quantity, intraday spike ≥10% blocks); per-trade risk cap (estimated premium × qty × SL% ≤ capital × 2%).
- **FR-ORD-4** [C] Optional **auto-hedge**: sell a further-OTM leg `AutoHedgeStrikeOffset` strikes away (default off).
- **FR-ORD-5** [C] **Trade Book**: open and closed positions with live LTP, P&L, SL, target, high-water mark. Total and daily P&L. Rebuilt from broker positions (source KITE_AUTO).
- **FR-ORD-6** [C] **Automatic exits** (these *do* place orders): auto-SL at entry × (1−SL%) (×0.7 on expiry day), target at 1.5× the SL distance, trailing SL from the high-water mark, timed **MIS exit at 15:15** (checked every 30 s), and close-all. Every automatic exit is logged with its reason.
- **FR-ORD-7** [C] **Kill switch**: halt new trading on max daily loss (₹10,000), max consecutive losses (3) or max concurrent positions (2). Manual reset command, logged.
- **FR-ORD-8** [C] Mark trades closed when the broker shows them flat (`MarkClosedFromBroker`).
- **FR-ORD-9** [C] Export trade history to Excel.
- **FR-ORD-10** [C → GAP] `Trading:AutoTrade` exists but is unused. Decide whether automated entry is ever in scope. If yes, it falls under the SEBI algo framework (§0.5).
- **FR-ORD-11** [I/NEW] Order state must be reconciled with broker order updates (postback/websocket). Today the entry price is the LTP at send time, not the fill price.

## 5.10 M10 — Dashboard (UI) [C]

Layout today (top to bottom): **header** (index selector NIFTY 50 / BANKNIFTY / SENSEX / ALL, LTP, trend badge, expiry-day badge, trading-phase badge, panels dropdown, AI accuracy badge, clock, Run Engine button); **global cues ticker** ("GIFT Nifty", S&P 500, Nasdaq, DXY, crude, sentiment, FII, DII, stale indicator); **information strip** (expiry, phase, trend, VWAP, max pain, PCR, gate x/y, IV rank, volume, regime, OI walls, divergence, sideways prediction); **ALL-mode mini tab bar**; **morning briefing** (pre-market only); **composite / factors / recommendation** row (composite score, MTF badges, alignment, established direction, confidence, 6 factor bars, recommendation, performance strip); **AI advisor** row; **AI signal history**; **right column**: PA analysis, pivots, methodology votes, trade signals (active signal, position size, Hero/Zero card, signal history, completed trade log), AI trade recs; **gamma risk** panel, max pain / PCR trend / VWAP band, order-flow imbalance, correlation dashboard; **options Greeks** dashboard; composite chart, OI strike chart, gamma-by-strike chart, OI change chart plus grid, per-strike gamma heatmap, buy/sell buttons; **analytics panel** (collapsible); **trade book**; toast overlay; order confirmation overlay. Collapsible embedded chart and a "Top picks" banner from the equity sector scanner.

Side panels: **Help** (resizable), **History Log**, **Risk Management** (loss progress bar, limits, toggles), **Logs** (filterable in-memory log viewer with level badges).

- **FR-UI-DASH-1** Show all of the above as live-updating widgets, grouped by decision priority (Direction → Levels → Conviction → Action), with per-widget loading, empty, stale and error states.
- **FR-UI-DASH-2** [NEW] Users can show, hide and rearrange widgets, with the layout persisted per user. The source dashboard is cluttered by any measure.

## 5.11 M11 — Chart workspace [C/D]

- **FR-CH-1** Candlestick chart for the selected index at **1m / 5m / 15m**, live in-flight bar (≈10 Hz throttle), "+ older day" history loading, startup history of `Chart:HistorySessionsOnStartup` sessions (0–5).
- **FR-CH-2** Toolbar verdict chips for **RSI, MACD, ADX**, live OHLC summary, MAX PAIN chip with delta, LTP chip, zoom/pan buttons, regime shading (Off / Strip / Full).
- **FR-CH-3** MTF cascade strip (D / 1H / 15M / 5M chips, aggregate, mode, agree %), with an expandable details panel (per-TF string, HTF target preview, liquidity pools, today's gate counters).
- **FR-CH-4** Overlays: VWAP ±1σ, entry/exit markers from the trade book, CVD divergence triangles, absorption diamonds, HTF trendlines, swing dots, horizontal levels (POC, VAH, VAL, Max Pain, OI walls, classic and Camarilla pivots), regime shading, active-signal levels, liquidity-pool bands, CRT/FVG overlays, reversal-watch markers, PA annotations, session date separators.
- **FR-CH-5** **Volume profile** side panel: bias chip (BUYERS / SELLERS / BALANCED), POC/VAH/VAL, yesterday's profile and **naked POCs**, histogram split by aggressor (inferred from LTP versus bid/ask). Bin size per index (NIFTY 5, BANKNIFTY 25, SENSEX 10). Persist today's profile at session end. If no cache exists, rebuild it from 1-min candles.
- **FR-CH-6** Volume sub-chart, CVD line, BAR VOL ticker with spike alert.
- **FR-CH-7** Crosshair readout, alert flash badge, keyboard shortcuts (e.g. Shift+R to fit Y), mouse pan/zoom.
- **FR-CH-8** **Price alerts**: right-click to add or delete a horizontal alert. Fires a Telegram plus an on-screen flash when crossed.
- **FR-CH-9** Per-symbol chart preferences (interval, regime mode, zoom range, alerts, active indicators), debounced 500 ms save.
- **FR-CH-10** Indicator panes (RSI / MACD / ADX) exist in code but are **hidden** in the UI today [D]. Decide whether to restore them.
- **FR-CH-11** In-app chart guide (quick tour, toolbar reference, overlays, markers, workflows, traps).

## 5.12 M12 — Pre-market intelligence [C]

- **FR-PM-1** Score four sub-areas, then the total: **Global** (GIFT-Nifty gap 40%, US S&P/Nasdaq 30%, DXY 15%, crude 15%), **Flows** (FII net 70%, DII absorption 30%), **Options** (PCR 40%, max pain vs spot 30%, IV level 30%), **Technicals** (daily trend 40%, intraday composite carry-over 40%, spot vs pivot 20%). Derive a bias label and colour, session type and primary bias.
- **FR-PM-2** **Risk-override banner** (amber/red when rules trigger), **sub-score conflict flag**, **India VIX vs its 20-day average**, **FII/DII 3-day and 5-day cumulative** flows (persisted daily).
- **FR-PM-3** **AI morning brief** (Claude): key drivers, session playbook (primary bias, entry zone, T1, T2, SL, preferred instrument), contrarian case, invalidation. Generating and error states. Uses prompt caching.
- **FR-PM-4** **Shadow accuracy tracking**: store each morning's thesis. At 15:35 IST fetch the day's 1-min candles and score bias accuracy, gap-direction accuracy, session-type accuracy and high-confidence calibration over a rolling window.
- **FR-PM-5** Refresh every 60 s in the pre-market window. Manual refresh. Global cues every 5 min.
- **FR-PM-6** [FIX] "GIFT Nifty" is currently proxied by `^NSEI` (NIFTY spot), which is not a pre-market indicator. Source a real GIFT Nifty feed, or relabel it.

## 5.13 M13 — AI advisor [C]

- **FR-AI-1** Send a structured market snapshot (factors, options analytics, PA, votes, levels, positions) to the Anthropic Messages API with a selectable **system prompt version** (V1, Merged, V3; prompt files in `Prompts/*.md`, including a 1,567-line "QuantMind v4" prompt). Model from config (currently `claude-sonnet-4-6`). Max tokens 600, temperature 0.3.
- **FR-AI-2** Modes: **Manual** (Ask AI button) and **Auto** (after every engine cycle). **[GAP/cost]**: Auto at a 30 s cadence is about 750 calls per session. Specify a rate limit or a trigger-on-change rule.
- **FR-AI-3** Parse the response into: action (normalised), strike, confidence, reasoning, risk warning, SL and target. Show it in the AI advisor row and the AI trade recs panel. "Accept advice" pre-fills an order ticket. It never auto-sends.
- **FR-AI-4** Log every prompt and raw response to disk (`AI_Prompt_Response/<Index>/<yyyy>/<MMM>/`) and Excel. Track accuracy (AI accuracy badge, performance digest, self-improvement loop).
- **FR-AI-5** [NEW] Model id and prompt are config. Show per-call cost and latency. Redact account and position details if the provider policy requires it.

## 5.14 M14 — Alerts and reports [C]

- **FR-AL-1** Channels: **Telegram** (primary), **Twilio SMS / WhatsApp** (configured, disabled by default).
- **FR-AL-2** Alert types: trade signal (entry/exit/Hero-Zero/NO_TRADE), AI advice, PA + pivot snapshot every 5 min in market hours, reversal watch, absorption, CVD divergence, depth imbalance, OI-wall breach, price alert, end-of-day **daily summary** (signal-fix performance), Tier 1+2 validation summary, sector bucket-transition alerts, pre-earnings digest.
- **FR-AL-3** Filters: enabled, entry-only, minimum confidence, cooldown seconds (60).
- **FR-AL-4** [FIX] Delivery failures must be retried and surfaced, not swallowed (audit #19). Fire-and-forget is not acceptable for trade alerts.
- **FR-AL-5** [NEW] In-app notification centre, plus web push as a Telegram alternative.

## 5.15 M15 — Options journal [C]

- **FR-JR-1** Grid of journal entries with a stats strip and a status bar. Editor for the selected entry. Analytics card.
- **FR-JR-2** **Pull from Kite**: import today's filled orders as journal stubs (orders → order trades), deduplicated by Kite order/trade id.
- **FR-JR-3** Fields: symbol, index, strike, CE/PE, direction, qty, entry/exit price and time, P&L, fees, source, **setup tag** (VWAP rejection/retest, pivot bounce/breakout, trendline break, liquidity sweep, range breakout, MTF aligned, NoSupply/absorption, ORB, expiry scalp, pre-event, AI recommendation, counter-trend fade, other), thesis, conviction, planned SL/target, outcome, **mistake tag** (moved stop, took profit early, held too long, revenge, FOMO, overtraded, didn't wait, oversized, ignored MTF conflict, …), lesson, and the auto-captured context at entry (spot, regime, MTF state, RSI/MACD/ADX verdicts, IV, time-of-day bucket, weekday).
- **FR-JR-4** Add a manual trade, save, delete, refresh.

## 5.16 M16 — Trade history and analytics [C]

- **FR-TH-1** Trade History tab: every recommendation and signal with date-time, source badge, index, direction, strike, spot, confidence, price/target, stop, reason (tooltip) and result. Filters and counters. Export.
- **FR-TH-2** Analytics panel: win rate, expectancy, P&L, and other stats (`TradeAnalyticsService`).
- **FR-TH-3** End-of-day factor-attribution and ensemble-agreement reports (DEFER).

## 5.17 M17 — Backtesting (options) [C]

- **FR-BT-1** **Fetch historical** candles from Kite for a date range (rate-limited) into the fixture cache. Bear-market range preset.
- **FR-BT-2** Replay through the trend engine to produce composite rows, then simulate the precision strategy with live-like gates. Summary cards, equity curve, trade list. Export to CSV.
- **FR-BT-3** Variants: **edge-filter backtest**, **run from ticks** (recorded tick fixtures), **volume (VPA) backtest** grouped by pattern, horizon, volume gate, EVR bucket, time-of-day and weekday.
- **FR-BT-4** Separate backtesters exist for CRT (with auto-tune), Hero/Zero (with synthetic option pricing and realised vol) and TPO. All DEFER with M8.
- **FR-BT-5** [FIX, critical] Backtest and live **must run the same engine code** with an injected clock. They must include PCR (null in replay today, and it carries 0.35 weight), compute R on the **premium** plane, apply **friction** (brokerage, STT, slippage), and load the full corpus (the `Sept`/`Sep` folder typo and TICKS pollution drop about 22% of it, per the audit).
- **FR-BT-6** A separate `BacktestWindow` view exists [C]. Fold it into the tab.

## 5.18 M18 — Equity: SIP-Worthy [C/D]

- **FR-SIP-1** **Fundamentals screener** (§2): inputs for symbol, sector, as-of date; quant filter (ROCE ≥15, ROE ≥15, D/E <0.5, pledge = 0, ASM stage, 5-year FCF list); qualitative gates (auditor, CFO, CFO tenure ≥3, auditor resigned in the last 5 years); valuation (PE now, 10-year median PE, sector PE); notes. Live verdict **SIP-WORTHY / WATCH / REJECT** with per-criterion Pass / Warn / Fail. Save the snapshot (upsert by symbol and date). "Start SIP" is enabled only on SIP-WORTHY.
- **FR-SIP-2** **New SIP draft**: symbol, sector, start date, monthly amount; **original thesis** (2 sentences) and **moat** (1 sentence), both **frozen on save**; Layer-1 baseline fundamentals; Layer-5 thresholds (pause at 2× and half at 1.5× the 10-year median PE, auto-computed); Layer-6 concentration cap (default 20%).
- **FR-SIP-3** **Activation ritual** (§4a): save draft → print the exit-trigger one-pager → tick "placed next to where I check prices" → type a signature → activate. Draft becomes Active.
- **FR-SIP-4** **Printable exit-trigger template** (print CSS, all six triggers with this stock's thresholds, signature line).
- **FR-SIP-5** **Active SIP cards**: status chip, LTP refreshed every 60 s, thesis, moat, amount, days running, estimated invested, trigger badges, border coloured by worst severity.
- **FR-SIP-6** **Auto triggers** every 60 s: **L4** technical (LTP < 200-DMA and ≥50% of the last ~125 days closed below), **L5** valuation (PE / 10-year median ≥1.5× warn, ≥2.0× fire), **L6** concentration (>15% warn, >20% fire). Badge plus an auto-written `ExitTriggerLog` row (`[auto]`, Severity), deduplicated on transitions and surviving restarts. **Never places orders.**
- **FR-SIP-7** **Quarterly review**: read-only details, trigger history, cool-off banner, review form (layer, trigger text, notes), actions **Log review / Pause / Resume / Trim staged / Begin exit (48-h cool-off) / Confirm exit** (enabled only after 48 h). Right column re-runs the §2 filter on the latest snapshot.
- **FR-SIP-8** **§5 framework backtest** against curated historical cases (Yes Bank, DHFL, Vakrangee, Bajaj Finance as the control): quarter-by-quarter layers fired, action, drawdown avoided.
- **FR-SIP-9** **§6 Sector scan**: resolve sector constituents (curated, plus niftyindices CSVs), run the framework per stock with concurrency 5 and per-symbol isolation, rank by composite score (60% fundamentals, 25% framework verdict, 15% technical above 200-DMA), buckets **Hot ≥70 / Watch ≥40 / Avoid**, percentile within sector, drill-down, CSV export, save as baseline, compare to baseline (promotions, demotions, additions, removals), Telegram transition alert, pre-earnings digest.
- **FR-SIP-10** **§7 Multi-sector scan** ("run all"), drill-down, CSV, weekly HTML digest.
- **FR-SIP-11** **§8 Schedules**: Daily / Weekly / Monthly + time of day, action (multi-sector or single-sector), post-actions (save baseline, compare and alert, earnings digest), enable/pause, run now, next-run display.
- **FR-SIP-12** **Score history** per symbol (trajectory chart) and a **Top-picks widget** on the dashboard from the latest scan.
- **FR-SIP-13** Fundamentals provider chain: curated cases → local JSON → Screener.in (HTML scrape, cached) → Yahoo quoteSummary (cached) → price enrichment. **[GAP]** Licensing and reliability on a server. See §8.

## 5.19 M19 — Equity: Trade Setups [C/D]

- **FR-TS-1** **Corpus banner**: balance, max risk per trade (balance × 1.5%), daily loss used/cap (3%), weekly loss used/cap (6%), PAPER MODE chip. Hitting a cap blocks new entries until the reset.
- **FR-TS-2** Mode state machine: Empty, Scanning, Entering, Open.
- **FR-TS-3** **Scanner** (§B.4) over the F&O universe (about 180 symbols; NIFTY 50 fallback): setups **BreakOut52W, RangeBreak, PullbackToMA, BounceOffMA, SectorRotation** with their rule definitions; score 0–10; highest score wins (R:R tie-break); progress, cancel, VIX chip and banner (≥22). Stage-1 hard rejects: close < ₹50, 20-day turnover < ₹50 Cr, ASM Stage-2/GSM (live list or snapshot, whichever is more severe), within 5 trading days of results. Clicking a result pre-fills the entry form.
- **FR-TS-4** **Trade entry**: symbol, sector, setup, date, entry, qty, **sacred stop**, T1, T2; live stop distance, total at risk, R:R (≥2.0 required), budget check; a rule-violation strip disables Open. Walls are re-checked at write time.
- **FR-TS-5** **Open trade cards**; stop can only move in the trade's favour; 30-day time-stop alert.
- **FR-TS-6** **Close trade**: exit price, charges, stopped-out flag, realised P&L preview; updates corpus and loss counters.
- **FR-TS-7** [GAP] The guide mentions trades "execute in the DB only" in paper mode, but there is a `KiteOrderIdEntry/Exit` field. Confirm whether live mode ever sends equity orders. My reading of the code is that it does not.

## 5.20 M20 — Equity walls (cross-cutting) [C/D]

- **FR-WALL-1** Symbol cannot be Active in both a SIP and a trade.
- **FR-WALL-2** **Ledger transfers** Trading ↔ Investment: from/to, amount, typed justification, **24-h cool-off**, cancel while pending, auto-execute after expiry (idempotent catch-up). Recently resolved list. **[FIX]** Wrap it in one transaction plus optimistic concurrency on the corpus balance (audit #7).
- **FR-WALL-3** New corpora default to paper mode.
- **FR-WALL-4** **ASM/GSM list**: fetch on startup and every 24 h from NSE archives (with fallback URL), upsert by day, banner grey / amber / red by age, manual refresh.
- **FR-WALL-5** **Annual journals**: SIP journal (aggregates, fires by layer, **top ignored fires**, per-SIP table, annual re-read of the frozen thesis and moat) and Trade journal (aggregates, setup distribution, best/worst, per-trade table). Year selector. Print one at a time. **Never a combined view.**
- **FR-WALL-6** **Mode-switch audit**: every SIP ↔ Trade sub-tab switch is logged, with a 1.5-s speed-bump banner.
- **FR-WALL-7** **Generic audit log** of every wall override (`WallAuditEntries`).
- **FR-WALL-8** Event calendar entries (results and so on) feed the earnings blackout.

## 5.21 M21 — Persistence, logging and export

- **FR-DATA-1** [C] Relational store for journals, equity, CRT log/tuning (16 tables, §6).
- **FR-DATA-2** [C] Time-series and research artefacts today written as files: daily tick/trend fixtures, OI snapshot CSV, trend CSV, validation CSV, trade outcomes, recommendations, market state, PA state, trade-signal workbooks, backtest exports, reversal-watch JSONL, snapshot JSONL, paper-trade ledgers, volume profiles, FII flow history, pre-market shadow records, Hero/Zero daily history, chart prefs, scan snapshots, score history, schedules, latest scan, fundamentals cache. **[FIX]** Many use non-atomic delete-then-move writes (audit #7). In the web version these become DB tables or object-store objects with atomic writes.
- **FR-DATA-3** [C] Excel loggers (`Trade_Signals_yyyy-MM-dd.xlsx`, `AI_Recommendations_…xlsx`) and an audit CSV every 5 min. The web version offers CSV, XLSX and Parquet export on demand instead of writing workbooks on the engine thread.
- **FR-DATA-4** [C] JSONL observability sinks for offline pandas analysis. Keep them, versioned (schema v2 fields: `warmup_ok`, `sigma_sample_size`, `minutesIntoSession`, `schema_version`, … per audit #15).
- **FR-DATA-5** [C] In-app log viewer (level filter, category, message, exception).
- **FR-DATA-6** [NEW] One-time **migration importer** for existing SQL Server data and `HistoricalFixtures/` (multi-year NIFTY/BANKNIFTY/SENSEX fixtures back to 2015–2021) into the web store.

## 5.22 M22 — Settings, help and admin

- **FR-SET-1** [C] Every `appsettings.json` section becomes editable settings with validation: Engine, Market, Mtf, Universe, Storage (gone in web), Audit, Participants, Trading, PrecisionStrategy, RiskManagement (incl. TimeRules, Greeks), Alerts, AiAdvisor, Chart, ReversalEntry (missing from the file today), HeroZero, Crt.
- **FR-SET-2** [NEW] Settings changes are versioned and audited. Risk-related changes during market hours need a confirmation.
- **FR-SET-3** [C] In-app help for the dashboard (factor explanations, score tables, decision matrix, daily workflow, risk rules), chart and equity (the user guides). Generate it from Markdown instead of hard-coded XAML.
- **FR-SET-4** [NEW] Health page: broker session state, tick lag, last engine cycle, data-source freshness (NSE, Yahoo, Screener), job schedules, alert delivery status.
