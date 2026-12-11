# Epic 3 — Composite engine and options analytics

**Goal:** compute the full trend composite, confidence, gamma risk, regime and options analytics every 30 s per underlying, with the legacy behaviour reproduced where it was right and corrected where the audit showed it was wrong. After this epic, every number the cockpit will show exists in the engine's `FactorCycle` stream.

**Porting rule:** port legacy pure functions with their tests. Where legacy behaviour is intentionally changed, the story says so and a test pins the new behaviour.

## Story 3.1 — Eight factor calculators with explicit weights

As the trader, I want each factor computed independently and visibly, so that I can see why the composite says what it says (FR-TE-1, FR-TE-2).

**Acceptance criteria**
1. Pure calculators in `Engine.Core`: Momentum (3-min decayed rolling window, dead zone 0.05%, ±0.15% → ±2), OI/PCR (futures build-up/covering logic with 0.15%/0.30% denominators, roll dampening above 20%, PCR term `clamp((PCR−1)×5, ±1)`), VWAP (trend score), Breadth, IV Skew, FII/DII (±500/±200 Cr), Depth (with velocity bonus, 0 when stale), OI-flow ROC.
2. Each returns a score in −2..+2, **or ABSTAIN** when its inputs are missing or stale. ABSTAIN is never 0.
3. The weights are explicit settings that must sum to 1.0 (validated on start). The defaults equal the legacy **effective** weights: Momentum 0.154, OI/PCR 0.194, VWAP 0.138, Breadth 0.100, IV skew 0.092, FII/DII 0.092, Depth 0.150, OI-flow ROC 0.080.
4. Ported legacy tests (`TrendEngineTests`, `VwapScoreTests`) pass, except where a test encodes a known defect; each such case is listed in the story's dev notes.
5. The PCR series comes from `market.oi_snapshot` written on 5-min slot boundaries, not from a CSV file.

## Story 3.2 — Composite, EMA smoothing and labels

As the trader, I want a single −100..+100 composite with stable labels, so that the headline direction doesn't flicker (FR-TE-3, FR-TE-8).

**Acceptance criteria**
1. Composite = 100 × Σ wᵢ·(scoreᵢ/2) over the factors that did not abstain, with the weights of abstaining factors redistributed proportionally. The number of abstaining factors is part of the output.
2. EMA with period `CompositeEmaPeriod` (10), **reset at session start**. The raw and smoothed values are both stored.
3. Labels: ≥+40 Strong Bullish, ≥+10 Bullish, ≤−10 Bearish, ≤−40 Strong Bearish, otherwise Neutral. Thresholds are settings.
4. A `FactorCycle` row is written every 30 s per underlying, with all inputs needed to recompute it (schema-versioned).
5. Test: Monday's first cycle is not influenced by Friday's EMA (audit #4).

## Story 3.3 — Signal confidence calculator

As the trader, I want a confidence number that reflects real agreement among the factors, so that "Strong" on weak agreement is visible as weak (FR-TE-4).

**Acceptance criteria**
1. Confidence = agreement (50%) + magnitude (30%) + freshness (20%), ported from `SignalConfidenceCalculator`.
2. **Changed from legacy:** agreement uses **all non-abstaining factors** (including Momentum, Depth and OI-flow ROC, which the legacy version excluded), weighted by factor weight.
3. The output includes a breakdown (agreeing, disagreeing, abstaining factor names).
4. Tests: the legacy "3 NEUTRAL + 1 BEAR = 100%" regression stays fixed; a strong composite with mixed factors yields lower confidence than the legacy formula.

## Story 3.4 — OI, PCR, max pain, walls and divergence

As the trader, I want the options-positioning picture computed each cycle, so that I know where support and resistance sit (FR-OA-1..5, FR-OA-7).

**Acceptance criteria**
1. Per cycle: PCR and its trend, max pain strike and the spot-to-max-pain delta, per-strike CE/PE OI, change in OI vs the session open and vs the previous 5-min slot, and an OI interpretation (fresh longs, short covering, long unwinding, short build-up).
2. OI walls: top-N OI strikes as support and resistance, with distance from spot in % and points.
3. Price-OI divergence: type and description.
4. Order-flow imbalance for CE and PE from 5-min slot deltas.
5. Golden tests against at least 3 imported days from Story 2.7.

## Story 3.5 — Gamma exposure, gamma risk and position Greeks

As the trader, I want dealer gamma and my own Greeks, so that I know when the market may pin or whip and what my positions are exposed to (FR-TE-5, FR-OA-2, FR-OA-12).

**Acceptance criteria**
1. Black-Scholes pricing, IV solve and Greeks ported from `OptionMath` (own erf approximation), with the legacy tests.
2. Per-strike GEX and net GEX; gamma risk Stable / Watch / Risk using the legacy rule (GEX, ATM distance, ATM IV change).
3. Position and portfolio delta, gamma, theta and vega for open positions (positions come from Epic 8; until then, the calculator is tested with fixtures).
4. Theta-burn and vega-crush warnings from the `RiskManagement.Greeks` settings.

## Story 3.6 — IV rank, expected move, pin risk, relative strength and correlation

As the trader, I want the volatility and cross-index context, so that I know whether a move has room left (FR-OA-6, FR-OA-8..11, FR-OA-13, FR-MD-6).

**Acceptance criteria**
1. IV percentile of ATM IV against its stored history, with a regime label.
2. Expected move from the ATM straddle, the % of it used so far, and actual vs expected range.
3. Pin risk on expiry days (proximity to max pain and to high-OI strikes).
4. NIFTY vs BANKNIFTY relative strength (leader, RS score, verdict) and correlation status (DIVERGING >0.5%, CONVERGING <0.2%, otherwise NORMAL).
5. Volume surge (level, ratio) and volatility contraction (sideways prediction).

## Story 3.7 — Regime classifier with hysteresis and recommendation text

As the trader, I want a stable regime label and a plain-language recommendation, so that I know which playbook applies right now (FR-TE-6, FR-TE-7, FR-TE-9, FR-TE-10).

**Acceptance criteria**
1. `RegimeClassifier` and `RegimeHysteresisTracker` ported nearly verbatim with their tests (2-bar hold, extreme-composite override), plus regime persistence time.
2. Recommendation: bias, regime and a trade note with suggested strikes, produced by a pure function from the cycle's outputs.
3. The established-direction state machine (5 voters, ±3 threshold, cooldowns) is ported with `DirectionResolverTests`.
4. Multi-timeframe composite agreement (ALIGNED / MIXED and so on) is computed from the composite history per timeframe.
5. Everything above is included in the `FactorCycle` event streamed to the App, and a CLI replay of an imported day prints a readable per-cycle summary.
