# Crypto Trading Tool - Requirements & Concept Definition

## Overview

A short-term trading tool focused on capturing small, repeatable price movements in ZCash (ZEC) on Binance. The strategy targets 1-2% gains through pattern recognition in aggregated candlestick (kline) data.

> **Reference Price:** ~$455 USDT (as of November 2025)
> 
> *All examples in this document use approximate values based on this price level. Adjust accordingly as market conditions change.*

---

## Scope

| Aspect | Decision |
|--------|----------|
| Exchange | Binance |
| Asset | ZEC (ZCash) |
| Trading Pair | ZEC/USDT (primary) |
| Strategy Type | Short-term / Swing trading |
| Target Gain | 1-2% per trade |
| Analysis Window | 1-5 hours of historical data |

---

## Core Concept

### The Hypothesis

ZEC exhibits repeatable micro-patterns within short timeframes. By analyzing multiple kline intervals simultaneously, we can identify:

1. **Trend direction** - Is price generally moving up, down, or sideways?
2. **Oscillation patterns** - Does price regularly bounce between support/resistance levels?
3. **Entry/exit signals** - When the pattern suggests a high-probability 1-2% move

### Data Sources (Binance Klines)

| Interval | Purpose |
|----------|---------|
| 5m | Micro-movements, entry timing |
| 15m | Short-term trend confirmation |
| 30m | Medium trend context |
| 1h | Broader trend direction |

---

## Trading Scenarios

### Scenario 1: Range-Bound Oscillation (Mean Reversion)

**Condition:** Price oscillates between identifiable support and resistance levels.

```
Resistance -------- $475.00 --------
                    ↓     ↑
                    ↓     ↑
Support    -------- $440.00 --------
```

*Example: ~8% range between $440 support and $475 resistance (based on current ZEC ~$455 levels)*

**Entry Rules:**
- Price touches or approaches support level (~$440)
- 5m candle shows rejection (wick below, close above)
- 15m RSI < 35 or oversold condition

**Exit Rules:**
- Price reaches resistance level (~$475) OR
- 1.5% gain achieved (~$6.50-7.00 move) OR
- Stop-loss at -1% triggered (~$4.40-4.55 loss)

**Validation:**
- Pattern must have repeated 3+ times in the last 5 hours
- Spread between support/resistance must be > 1.5%

---

### Scenario 2: Momentum Continuation

**Condition:** Clear directional trend with pullbacks.

```
        /\    /\    /\
       /  \  /  \  /  \  ← Higher highs ($460 → $468 → $475)
      /    \/    \/    \
     /                   ← Higher lows ($448 → $455 → $462)
```

*Example: Uptrend from $448 with ~1-2% pullbacks before continuing higher*

**Entry Rules:**
- 1h kline shows clear uptrend (or downtrend for short)
- Price pulls back 0.5-1% from recent high (~$2.30-4.55 dip from $455)
- 15m shows reversal candle (hammer, engulfing)

**Exit Rules:**
- Price reaches previous high + 0.5% (~$460 → $462.30) OR
- 2% gain achieved (~$9.10 profit per ZEC) OR
- Trend break (lower low in uptrend)

---

### Scenario 3: Breakout

**Condition:** Price consolidates then breaks out of range.

*Example: ZEC consolidates between $440-$475, then breaks above $475 resistance*

**Entry Rules:**
- Price breaks above resistance ($475) with increased volume
- Confirmation candle closes above breakout level
- Multiple timeframes align (5m, 15m, 30m all bullish)

**Exit Rules:**
- Target: Previous range height added to breakout point
  - Range: $475 - $440 = $35
  - Target: $475 + $35 = $510
- Stop-loss: Just below breakout level (~$470)

---

## Key Metrics to Calculate

### For Trend Analysis

| Metric | Calculation | Purpose |
|--------|-------------|---------|
| Price Change % | `(close - open) / open * 100` | Direction strength |
| Trend Consistency | Count of candles in same direction | Trend reliability |
| Average True Range (ATR) | Volatility measure | Position sizing |
| Support/Resistance | Recent swing highs/lows | Entry/exit levels |

### For Pattern Recognition

| Metric | Calculation | Purpose |
|--------|-------------|---------|
| Oscillation Count | Times price reversed at S/R | Pattern reliability |
| Average Bounce % | Mean return from S/R touch | Expected gain |
| Time Between Reversals | Candles between S/R touches | Trade duration estimate |

---

## Technical Indicators

To increase win probability, the tool incorporates multiple technical indicators that **confirm or filter** trade signals. Each indicator serves a specific purpose and is weighted based on the current market scenario.

### Indicator Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         INDICATOR STACK                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  TREND                    MOMENTUM                  VOLATILITY              │
│  ═════                    ════════                  ══════════              │
│  • EMA (8, 21, 55)        • RSI (14)                • ATR (14)              │
│  • VWAP                   • Stochastic RSI          • Bollinger Bands       │
│                           • MACD                    • BB Width              │
│                                                                             │
│  VOLUME                   ORDER BOOK                CONFIRMATION            │
│  ══════                   ══════════                ════════════            │
│  • Relative Volume        • Bid/Ask Imbalance      • Multi-timeframe       │
│  • OBV (On-Balance Vol)   • Support/Resistance     • Divergence            │
│  • Volume Delta           • Large Orders (Walls)   • Confluence Score      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1. RSI (Relative Strength Index)

**Purpose:** Identify overbought/oversold conditions and momentum shifts.

| Parameter | Value |
|-----------|-------|
| Period | 14 |
| Overbought | > 70 |
| Oversold | < 30 |
| Neutral zone | 40-60 |

**Application by Scenario:**

| Scenario | RSI Usage | Signal Enhancement |
|----------|-----------|-------------------|
| Range-bound | Entry when RSI < 30 at support | +15% confidence |
| Range-bound | Exit when RSI > 70 at resistance | Confirms exit |
| Momentum | RSI 50-70 confirms uptrend | +10% confidence |
| Breakout | RSI > 50 and rising confirms breakout | +10% confidence |

**RSI Divergence Detection:**

```
Bullish Divergence (Strong buy signal):
├─ Price: Lower low
├─ RSI: Higher low
└─ Signal: Momentum shifting up despite price drop

Bearish Divergence (Strong sell signal):
├─ Price: Higher high
├─ RSI: Lower high
└─ Signal: Momentum weakening despite price rise

Divergence adds +20% confidence to signals
```

### 2. Stochastic RSI

**Purpose:** More sensitive than regular RSI, better for short-term trades.

| Parameter | Value |
|-----------|-------|
| RSI Period | 14 |
| Stochastic Period | 14 |
| K Smoothing | 3 |
| D Smoothing | 3 |
| Overbought | > 80 |
| Oversold | < 20 |

**Application:**

```
Buy Signal:
├─ %K crosses above %D
├─ Both below 20 (oversold)
└─ Confidence boost: +10%

Sell Signal:
├─ %K crosses below %D
├─ Both above 80 (overbought)
└─ Confidence boost: +10%
```

### 3. MACD (Moving Average Convergence Divergence)

**Purpose:** Trend direction and momentum strength.

| Parameter | Value |
|-----------|-------|
| Fast EMA | 12 |
| Slow EMA | 26 |
| Signal Line | 9 |

**Application:**

| Signal | Condition | Confidence |
|--------|-----------|------------|
| Bullish crossover | MACD crosses above signal | +10% |
| Bearish crossover | MACD crosses below signal | -10% (avoid longs) |
| Histogram growing | Momentum increasing | +5% |
| Histogram shrinking | Momentum weakening | Early exit warning |

### 4. EMA (Exponential Moving Averages)

**Purpose:** Dynamic support/resistance and trend direction.

| EMA | Period | Purpose |
|-----|--------|---------|
| Fast | 8 | Short-term trend, entry timing |
| Medium | 21 | Primary trend direction |
| Slow | 55 | Major trend, strong S/R |

**Application:**

```
Bullish Setup:
├─ Price > EMA 8 > EMA 21 > EMA 55
├─ All EMAs sloping up
└─ Confidence: +15%

Bearish Setup:
├─ Price < EMA 8 < EMA 21 < EMA 55
├─ All EMAs sloping down
└─ Action: Avoid longs or consider shorts

EMA as Support (in uptrend):
├─ Price pulls back to EMA 21
├─ Bounces with volume
└─ Entry signal for Momentum scenario
```

### 5. VWAP (Volume Weighted Average Price)

**Purpose:** Institutional reference price, intraday S/R.

**Application:**

| Condition | Interpretation | Action |
|-----------|----------------|--------|
| Price > VWAP | Bullish bias | Favor long entries |
| Price < VWAP | Bearish bias | Favor short entries or avoid |
| Price bounces off VWAP | Dynamic support/resistance | Entry point |
| Price far from VWAP | Mean reversion likely | Caution on new entries |

```
VWAP Bands (±1, ±2 standard deviations):
├─ Upper band 2: Extremely overbought
├─ Upper band 1: Overbought, potential resistance
├─ VWAP: Fair value
├─ Lower band 1: Oversold, potential support
└─ Lower band 2: Extremely oversold

Range-bound: Buy at lower band, sell at upper band
```

### 6. Bollinger Bands

**Purpose:** Volatility measurement and mean reversion signals.

| Parameter | Value |
|-----------|-------|
| Period | 20 |
| Std Dev | 2 |

**Application by Scenario:**

| Scenario | Bollinger Usage | Signal |
|----------|-----------------|--------|
| Range-bound | Price touches lower band | Buy signal (+10%) |
| Range-bound | Price touches upper band | Sell signal |
| Breakout | Band squeeze (narrow width) | Breakout imminent |
| Breakout | Price closes outside band with volume | Confirm breakout (+15%) |
| All | Price returns inside after touching | Mean reversion entry |

**Bollinger Band Width (Squeeze Detection):**

```
BB Width = (Upper Band - Lower Band) / Middle Band

Squeeze Condition:
├─ BB Width at 20-period low
├─ Indicates: Low volatility, big move coming
├─ Wait for: Direction confirmation before entry
└─ Breakout confidence: +20% when squeeze releases
```

### 7. ATR (Average True Range)

**Purpose:** Volatility measurement for stop-loss and position sizing.

| Parameter | Value |
|-----------|-------|
| Period | 14 |

**Application:**

```
Stop-Loss Placement:
├─ Range-bound: 1.0 × ATR below entry
├─ Momentum: 1.5 × ATR below entry
├─ Breakout: 2.0 × ATR below breakout level
└─ Adapts to current volatility automatically

Trade Filter:
├─ ATR < 0.5% of price → Too low volatility, skip trades
├─ ATR > 3% of price → Too high volatility, reduce size
└─ ATR 0.5-2% → Ideal trading conditions

Example at $455:
├─ ATR = $4.55 (1%)
├─ Stop-loss for range-bound: $455 - $4.55 = $450.45
└─ Target (1.5:1 R/R): $455 + $6.83 = $461.83
```

### 8. Volume Analysis

**Purpose:** Confirm price movements and detect potential reversals.

#### Relative Volume (RVOL)

```
RVOL = Current Volume / Average Volume (20 periods)

Interpretation:
├─ RVOL < 0.5: Very low volume, weak move, avoid
├─ RVOL 0.5-1.0: Below average, cautious
├─ RVOL 1.0-1.5: Normal, proceed with signals
├─ RVOL 1.5-2.0: Above average, strong confirmation (+10%)
└─ RVOL > 2.0: High volume, very strong move (+15%)

Breakout Validation:
├─ Breakout with RVOL > 1.5: Confirmed (+15%)
├─ Breakout with RVOL < 1.0: Likely false breakout, skip
```

#### On-Balance Volume (OBV)

```
OBV Trend vs Price Trend:
├─ Both rising: Confirmed uptrend (+10%)
├─ Both falling: Confirmed downtrend (avoid longs)
├─ Price rising, OBV falling: Bearish divergence ⚠️
├─ Price falling, OBV rising: Bullish divergence (+15%)

OBV divergence often precedes price reversals by 2-5 candles
```

#### Volume Delta (Buy vs Sell Volume)

```
Volume Delta = Buy Volume - Sell Volume

Interpretation:
├─ Positive delta at support: Buyers stepping in (+10%)
├─ Negative delta at resistance: Sellers defending (+10% for short)
├─ Divergence: Delta positive but price falling = accumulation
```

### 9. Order Book Analysis

**Purpose:** Real-time validation of support/resistance levels.

#### Bid/Ask Imbalance

```
Imbalance Ratio = Total Bid Volume / Total Ask Volume

Interpretation:
├─ Ratio > 1.5: Strong buy pressure, bullish (+10%)
├─ Ratio 0.8-1.2: Balanced, neutral
├─ Ratio < 0.7: Strong sell pressure, bearish (-10% for longs)
```

#### Support/Resistance Walls

```
Detection:
├─ Large orders (> 5x average) at specific price
├─ Acts as magnet (price drawn to it) or barrier
└─ Updates in real-time as orders fill/cancel

Example:
├─ Large bid wall at $450 (500 ZEC)
├─ Validates $450 as strong support
├─ Increases confidence for range-bound buy at $450 (+15%)

Warning:
├─ Walls can be spoofed (placed then canceled)
├─ Monitor for wall stability (present for > 5 minutes)
└─ Reduce confidence if wall disappears: -10%
```

### Indicator Confluence Scoring

The tool calculates a **confluence score** by combining all indicator signals:

```
══════════════════════════════════════════════════════════════
 CONFLUENCE SCORE CALCULATION
══════════════════════════════════════════════════════════════

 Signal: BUY @ $448.50 (Support bounce)

 Base confidence: 50%

 INDICATOR SCORES:
 ──────────────────────────────────────────────────────────────
 RSI (28 - oversold)                              +15%
 Stochastic RSI crossover in oversold             +10%
 Price at lower Bollinger Band                    +10%
 Price above VWAP                                  +5%
 EMA 8 > EMA 21 (short-term uptrend)              +5%
 RVOL = 1.8 (above average volume)               +10%
 OBV rising (accumulation)                        +5%
 Order book bid/ask ratio = 1.6                  +10%
 Large bid wall at $447                          +10%
 ATR = 1.2% (good volatility)                     +0% (neutral)
 No RSI divergence                                +0% (neutral)
 ──────────────────────────────────────────────────────────────
 
 TOTAL CONFLUENCE SCORE:                          130%
 
 DECISION THRESHOLDS:
 ├─ Score < 70%:  NO TRADE (insufficient confirmation)
 ├─ Score 70-90%: WEAK signal (reduce position size by 50%)
 ├─ Score 90-110%: NORMAL signal (standard position size)
 └─ Score > 110%: STRONG signal (can increase size by 25%)

 This signal: STRONG ✅ (proceed with entry)

══════════════════════════════════════════════════════════════
```

### Indicator Settings by Scenario

| Indicator | Range-Bound Weight | Momentum Weight | Breakout Weight |
|-----------|-------------------|-----------------|-----------------|
| RSI | High (20%) | Medium (10%) | Low (5%) |
| Stochastic RSI | High (15%) | Medium (10%) | Low (5%) |
| MACD | Low (5%) | High (15%) | Medium (10%) |
| EMA alignment | Low (5%) | High (20%) | Medium (10%) |
| VWAP | Medium (10%) | Medium (10%) | Low (5%) |
| Bollinger Bands | High (20%) | Low (5%) | High (15%) |
| BB Squeeze | Low (5%) | Low (5%) | High (20%) |
| Volume (RVOL) | Medium (10%) | Medium (10%) | High (20%) |
| OBV | Medium (10%) | High (15%) | Medium (10%) |
| Order Book | High (15%) | Low (5%) | Medium (10%) |

### Multi-Timeframe Confirmation

Signals are stronger when multiple timeframes align:

```
Timeframe Alignment Check:
──────────────────────────────────────────────────────────────
 Timeframe │ Trend  │ RSI    │ MACD      │ Aligned?
───────────┼────────┼────────┼───────────┼──────────
 5m        │ Bullish│ 32 (↑) │ Bullish   │ ✅
 15m       │ Bullish│ 45 (↑) │ Bullish   │ ✅
 30m       │ Neutral│ 52     │ Neutral   │ ⚠️
 1h        │ Bullish│ 48 (↑) │ Bullish   │ ✅
──────────────────────────────────────────────────────────────
 Alignment: 3/4 timeframes bullish

 Scoring:
 ├─ 4/4 aligned: +20% confidence
 ├─ 3/4 aligned: +10% confidence
 ├─ 2/4 aligned: +0% (proceed with caution)
 └─ 1/4 aligned: -20% (likely skip trade)
```

### Indicator Dashboard (CLI)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ TECHNICAL INDICATORS                                    ZEC/USDT @ $455.20 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  MOMENTUM              │  TREND                 │  VOLATILITY               │
│  ════════              │  ═════                 │  ══════════               │
│  RSI:      42.3  ──    │  EMA 8:   $454.80  ▲   │  ATR:     $5.12 (1.1%)   │
│  StochRSI: 38/45 ──    │  EMA 21:  $452.30  ▲   │  BB Width: 2.8%  ──      │
│  MACD:    +0.82  ▲     │  EMA 55:  $448.90  ▲   │  BB Upper: $463.50       │
│  Histogram: ████       │  VWAP:    $453.20      │  BB Lower: $446.80       │
│                        │  Trend:   BULLISH      │  Squeeze:  NO            │
│                                                                             │
│  VOLUME                │  ORDER BOOK            │  CONFLUENCE               │
│  ══════                │  ══════════            │  ═══════════              │
│  RVOL:    1.4x   ▲     │  Bid/Ask: 1.35  ▲      │  Score:   87%            │
│  OBV:     Rising ▲     │  Bid Wall: $450 (2k)   │  Signal:  WEAK BUY       │
│  Delta:   +12.5k       │  Ask Wall: $462 (1.5k) │  Action:  REDUCE SIZE    │
│                        │  Spread:  0.02%        │                          │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  MTF ALIGNMENT: 5m ✅ | 15m ✅ | 30m ⚠️ | 1h ✅    (3/4 Bullish = +10%)    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Decision Framework

```
┌─────────────────────────────────────────────────────────────┐
│                    FETCH KLINE DATA                         │
│              (5m, 15m, 30m, 1h - last 5 hours)             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 IDENTIFY MARKET REGIME                      │
│                                                             │
│   □ Range-bound (oscillating between S/R)                  │
│   □ Trending (clear direction with higher highs/lows)      │
│   □ Breakout (consolidation ending)                        │
│   □ Choppy (no clear pattern) → NO TRADE                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              VALIDATE PATTERN RELIABILITY                   │
│                                                             │
│   □ Pattern repeated 3+ times? (required)                  │
│   □ Potential gain > 1.5%? (required)                      │
│   □ Risk/reward ratio > 1.5:1? (required)                  │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌────────┴────────┐
                    │                 │
              All YES?           Any NO?
                    │                 │
                    ▼                 ▼
            ┌───────────┐      ┌───────────┐
            │  SIGNAL   │      │ NO TRADE  │
            │  ENTRY    │      │   WAIT    │
            └───────────┘      └───────────┘
```

---

## Risk Management

### Position Sizing

- **Max position:** X% of portfolio per trade (to be defined)
- **Based on:** Stop-loss distance and account risk tolerance

### Stop-Loss Rules

| Scenario | Stop-Loss | Example (at ~$455) |
|----------|-----------|-------------------|
| Range-bound | Below support - 0.3% | Entry at $442 → SL at $438.70 |
| Momentum | Below last higher low | Higher low at $448 → SL at $444 |
| Breakout | Below breakout level - 0.2% | Breakout at $475 → SL at $470 |

### Circuit Breakers

- **Daily loss limit:** -X% of portfolio → stop trading for 24h
- **Consecutive losses:** 3 losses in a row → pause and review
- **Low volatility:** ATR below threshold → no trades (insufficient movement)

---

## Capital & Risk Configuration

All capital and risk parameters are **configurable via Web UI and CLI**, allowing adjustments without code changes.

### Configuration Parameters

| Parameter | Description | Default | Range |
|-----------|-------------|---------|-------|
| `initial_capital` | Starting amount in USDT | - | Min: $100 |
| `max_risk_per_trade` | Max % of capital to risk per trade | 2% | 0.5% - 10% |
| `position_size_mode` | How to calculate position size | `risk_based` | `fixed`, `risk_based`, `percentage` |
| `position_size_pct` | % of capital per trade (if mode=percentage) | 100% | 10% - 100% |
| `daily_loss_limit` | Max daily loss before circuit breaker | 5% | 1% - 20% |
| `max_consecutive_losses` | Pause after N consecutive losses | 3 | 2 - 10 |
| `max_open_positions` | Max simultaneous trades | 1 | 1 - 5 |
| `max_daily_trades` | Max trades per day (0 = unlimited) | 0 | 0 - 50 |

### Position Sizing Modes

#### 1. Fixed Amount (`fixed`)

Always trade a fixed USDT amount regardless of stop-loss distance.

```
Example:
├─ Capital: $1,000
├─ Fixed amount: $500
├─ Entry: $455.00
├─ Stop-loss: $450.45 (-1%)
└─ Position: $500 / $455 = 1.10 ZEC
```

#### 2. Risk-Based (`risk_based`) — Recommended

Position size is calculated based on max risk per trade and stop-loss distance.

```
Formula:
Position Size = (Capital × Max Risk %) / (Entry - Stop Loss)

Example:
├─ Capital: $1,000
├─ Max risk per trade: 2% ($20)
├─ Entry: $455.00
├─ Stop-loss: $450.45 (-1%, $4.55 distance)
├─ Position: $20 / $4.55 = 4.40 ZEC
└─ Position value: 4.40 × $455 = $2,002
   (uses leverage or limits to available capital)

With capital limit applied:
├─ Max position: $1,000 (100% of capital)
├─ Actual position: $1,000 / $455 = 2.20 ZEC
└─ Actual risk: 2.20 × $4.55 = $10.01 (1%)
```

#### 3. Percentage of Capital (`percentage`)

Always use a fixed percentage of current capital.

```
Example:
├─ Capital: $1,000
├─ Percentage: 50%
├─ Entry: $455.00
└─ Position: $500 / $455 = 1.10 ZEC
```

### CLI Configuration

```bash
# Set initial capital
trade config --capital 1000

# Set risk parameters
trade config --max-risk 2 --daily-loss-limit 5

# Set position sizing mode
trade config --position-mode risk_based

# View current config
trade config --show

# Start with custom capital (overrides config)
trade simulate --capital 5000

# Full example
trade simulate \
  --capital 2000 \
  --max-risk 1.5 \
  --daily-loss-limit 3 \
  --position-mode percentage \
  --position-size 75
```

### Web UI Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ⚙️ SETTINGS > Capital & Risk                                    [Save]    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CAPITAL                                                                    │
│  ━━━━━━━                                                                    │
│                                                                             │
│  Initial Capital (USDT)     [    1,000.00    ]                             │
│                                                                             │
│  Current Balance            $1,287.50  (+28.75%)                           │
│                                                                             │
│                                                                             │
│  POSITION SIZING                                                            │
│  ━━━━━━━━━━━━━━━                                                            │
│                                                                             │
│  Mode    (•) Risk-Based   ( ) Fixed Amount   ( ) Percentage                │
│                                                                             │
│  Max Risk per Trade         [  2.0  ] %      ← Max loss if stop-loss hit   │
│                                                                             │
│  Position Size              [  100  ] %      ← % of capital per trade      │
│                             (capped by available capital)                   │
│                                                                             │
│                                                                             │
│  RISK LIMITS                                                                │
│  ━━━━━━━━━━━                                                                │
│                                                                             │
│  Daily Loss Limit           [  5.0  ] %      ← Pause trading if exceeded   │
│                                                                             │
│  Max Consecutive Losses     [   3   ]        ← Pause after N losses        │
│                                                                             │
│  Max Open Positions         [   1   ]        ← Simultaneous trades         │
│                                                                             │
│  Max Daily Trades           [   0   ]        ← 0 = unlimited               │
│                                                                             │
│                                                                             │
│  CURRENT SESSION RISK STATUS                                                │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━                                                 │
│                                                                             │
│  Today's P/L:          +$27.38 (+2.74%)     ✅ Within limits               │
│  Daily Loss Remaining: $64.38 (5%)          ████████████████░░░░           │
│  Consecutive Losses:   0                    ✅ No streak                   │
│  Trades Today:         4                    ✅ No limit set                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Circuit Breaker Behavior

When a limit is hit, the tool automatically pauses trading:

```
══════════════════════════════════════════════════════════════
 ⚠️  CIRCUIT BREAKER TRIGGERED
══════════════════════════════════════════════════════════════

 Reason: Daily loss limit reached

 Daily Loss:    -$52.40 (-5.24%)
 Limit:         -5.00%
 Exceeded by:   -0.24%

 Trading is PAUSED until: 2025-11-30 00:00:00 (America/Sao_Paulo)

 Options:
 ├─ Wait for automatic resume tomorrow
 ├─ Manually override: trade resume --force
 └─ Adjust limit: trade config --daily-loss-limit 7

 ⚠️  Forcing resume is not recommended after hitting limits.
     Consider reviewing your strategy before continuing.

══════════════════════════════════════════════════════════════
```

**Circuit Breaker Types:**

| Trigger | Action | Auto Resume |
|---------|--------|-------------|
| Daily loss limit | Pause all trading | Next day (midnight local) |
| Consecutive losses | Pause all trading | After manual review |
| Max daily trades | Stop opening new positions | Next day (midnight local) |
| Low volatility | Skip signals | When volatility returns |

### Suggested Defaults by Risk Profile

| Profile | Max Risk/Trade | Daily Limit | Consecutive | Position Size |
|---------|----------------|-------------|-------------|---------------|
| Conservative | 1% | 3% | 2 | 50% |
| Moderate | 2% | 5% | 3 | 75% |
| Aggressive | 3% | 8% | 4 | 100% |

```bash
# Apply a preset profile
trade config --profile conservative
trade config --profile moderate
trade config --profile aggressive
```

---

## Execution Strategy

This section defines **how orders are placed and managed** to minimize slippage, handle edge cases, and maximize execution quality.

### Order Type Strategy

The tool uses a **hybrid approach** — choosing the optimal order type based on the situation:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ORDER TYPE DECISION MATRIX                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SITUATION                           │  ORDER TYPE    │  REASON             │
│  ═══════════════════════════════════════════════════════════════════════   │
│                                                                             │
│  ENTRY - Normal conditions           │  LIMIT         │  Better price       │
│  ENTRY - Fast breakout               │  MARKET        │  Speed critical     │
│  ENTRY - Limit not filled (timeout)  │  MARKET        │  Ensure execution   │
│                                                                             │
│  EXIT - Take profit target           │  LIMIT         │  Get exact target   │
│  EXIT - Stop-loss triggered          │  MARKET        │  Guarantee exit     │
│  EXIT - Urgent (signal reversal)     │  MARKET        │  Speed critical     │
│                                                                             │
│  PARTIAL FILL - Entry                │  Wait/Retry    │  Complete position  │
│  PARTIAL FILL - Exit                 │  MARKET remain │  Close fully        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Entry Order Execution

#### Default: Limit Order with Timeout

For most entries, use a **limit order** to get a better price, with automatic fallback to market order:

```
ENTRY EXECUTION FLOW
═══════════════════════════════════════════════════════════════════════════

 Signal: BUY @ $455.00 (support bounce)

 Step 1: Place Limit Order
 ├─ Price: $455.00 (signal price)
 ├─ Or: $455.10 (signal + 0.02% buffer for faster fill)
 ├─ Size: 2.20 ZEC
 └─ Timeout: 30 seconds

 Step 2: Monitor Fill Status
 ┌──────────────────────────────────────────────────────────────────────┐
 │  [0s]  Limit order placed @ $455.10                                  │
 │  [5s]  Partial fill: 0.8 ZEC @ $455.08                               │
 │  [12s] Partial fill: 1.0 ZEC @ $455.10                               │
 │  [18s] Remaining: 0.4 ZEC unfilled                                   │
 │  [30s] Timeout reached                                               │
 └──────────────────────────────────────────────────────────────────────┘

 Step 3: Handle Unfilled Portion
 ├─ Option A (default): Cancel remaining, market order for 0.4 ZEC
 ├─ Option B: Accept partial fill (1.8 ZEC), reduce position
 └─ Option C: Cancel all, retry with full market order

 Result:
 ├─ Filled: 1.8 ZEC @ $455.09 (limit) + 0.4 ZEC @ $455.25 (market)
 ├─ Average entry: $455.12
 ├─ Slippage: +$0.12 (+0.03%) ✅ Within tolerance
 └─ Position opened successfully

═══════════════════════════════════════════════════════════════════════════
```

#### Breakout: Immediate Market Order

For breakout scenarios where speed matters, use **market order** immediately:

```
BREAKOUT ENTRY
═══════════════════════════════════════════════════════════════════════════

 Signal: BUY @ $475.20 (breakout above resistance)

 Reason for Market Order:
 ├─ Price moving fast after breakout
 ├─ Waiting for limit fill risks missing the move
 └─ Slippage acceptable if breakout is valid

 Execution:
 ├─ Market order: 2.10 ZEC
 ├─ Filled: 2.10 ZEC @ $475.85
 ├─ Slippage: +$0.65 (+0.14%) ⚠️ Acceptable for breakout
 └─ Position opened

 Slippage Protection:
 ├─ Max slippage: 0.3% for breakouts (configurable)
 ├─ If spread > 0.3%: Abort entry, signal "poor liquidity"
 └─ Check order book depth before executing

═══════════════════════════════════════════════════════════════════════════
```

### Exit Order Execution

#### Take-Profit: Limit Order (Pre-placed)

```
TAKE-PROFIT EXECUTION
═══════════════════════════════════════════════════════════════════════════

 Position: 2.20 ZEC @ $455.00 entry
 Target: +1.5% = $461.83

 Strategy: Place limit sell immediately after entry

 Order Placed:
 ├─ Type: LIMIT SELL
 ├─ Price: $461.83
 ├─ Size: 2.20 ZEC
 ├─ Time-in-force: GTC (Good Till Cancelled)
 └─ Status: Open, waiting for fill

 Execution:
 ├─ [2h 15m later] Price reaches $461.83
 ├─ Limit order filled @ $461.83
 ├─ Slippage: $0.00 (exact target) ✅
 └─ Trade closed with +1.5% profit

═══════════════════════════════════════════════════════════════════════════
```

#### Stop-Loss: OCO Order or Monitored Market

```
STOP-LOSS EXECUTION
═══════════════════════════════════════════════════════════════════════════

 Position: 2.20 ZEC @ $455.00 entry
 Stop-Loss: -1.0% = $450.45

 Option A: OCO Order (One-Cancels-Other) — RECOMMENDED
 ├─ If supported by exchange
 ├─ Place simultaneously with take-profit
 ├─ When one fills, other is automatically cancelled
 └─ No monitoring needed

 Option B: Monitored Stop (Fallback)
 ├─ Tool monitors price in real-time
 ├─ When price crosses $450.45:
 │   ├─ Immediately send MARKET SELL
 │   ├─ Filled: 2.20 ZEC @ $450.20
 │   ├─ Slippage: -$0.25 (-0.06%) — Expected during fast moves
 │   └─ Trade closed with -1.06% loss
 └─ Latency risk: ~100-500ms from signal to execution

 Why MARKET Order for Stop-Loss:
 ├─ Limit order might not fill if price is falling fast
 ├─ Guarantees exit, even at worse price
 └─ Limiting losses is more important than saving a few cents

═══════════════════════════════════════════════════════════════════════════
```

### Slippage Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ⚙️ EXECUTION SETTINGS                                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SLIPPAGE TOLERANCE                                                         │
│  ═══════════════════                                                        │
│                                                                             │
│  Default Tolerance           [  0.10  ] %    ← Normal conditions            │
│  Breakout Tolerance          [  0.30  ] %    ← Accept more for breakouts    │
│  Maximum Tolerance           [  0.50  ] %    ← Abort if exceeded            │
│                                                                             │
│  Behavior when exceeded:                                                    │
│  (•) Abort order and notify                                                 │
│  ( ) Execute anyway with warning                                            │
│  ( ) Retry with limit order                                                 │
│                                                                             │
│  ORDER TIMING                                                               │
│  ════════════                                                               │
│                                                                             │
│  Limit Order Timeout         [   30   ] sec  ← Before fallback to market   │
│  Partial Fill Threshold      [   80   ] %    ← Accept if this % filled     │
│  Retry Attempts              [    2   ]      ← Times to retry failed order │
│  Retry Delay                 [    5   ] sec  ← Between retry attempts       │
│                                                                             │
│  ORDER BOOK REQUIREMENTS                                                    │
│  ═══════════════════════                                                    │
│                                                                             │
│  Min Liquidity (bid/ask)     [ 10,000 ] USDT ← Skip if order book too thin │
│  Max Spread                  [  0.15  ] %    ← Skip if spread too wide      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `slippage_tolerance` | 0.10% | 0.05-0.50% | Max acceptable slippage |
| `breakout_slippage` | 0.30% | 0.10-0.50% | Higher tolerance for breakouts |
| `max_slippage` | 0.50% | 0.20-1.00% | Abort threshold |
| `limit_timeout` | 30s | 10-120s | Wait for limit fill |
| `partial_fill_threshold` | 80% | 50-100% | Min fill to accept |
| `retry_attempts` | 2 | 0-5 | Retry failed orders |
| `min_liquidity` | $10,000 | $1,000-$100,000 | Order book depth |
| `max_spread` | 0.15% | 0.05-0.50% | Bid-ask spread limit |

### Partial Fill Handling

```
PARTIAL FILL SCENARIOS
═══════════════════════════════════════════════════════════════════════════

SCENARIO 1: Entry Partial Fill (Below Threshold)
─────────────────────────────────────────────────────────────────────────────
 Order: BUY 2.20 ZEC @ $455.00 LIMIT
 Filled: 1.20 ZEC (55%) after 30s timeout
 Threshold: 80%
 
 Action: 
 ├─ Cancel remaining limit order
 ├─ Evaluate: Should we complete with market order?
 │   ├─ Current price: $455.80 (+0.18% from signal)
 │   ├─ Within slippage tolerance? YES (0.18% < 0.30%)
 │   └─ Decision: Market order for remaining 1.00 ZEC
 ├─ Market fill: 1.00 ZEC @ $455.85
 └─ Final position: 2.20 ZEC @ avg $455.37


SCENARIO 2: Entry Partial Fill (Price Moved Away)
─────────────────────────────────────────────────────────────────────────────
 Order: BUY 2.20 ZEC @ $455.00 LIMIT
 Filled: 0.80 ZEC (36%) after 30s timeout
 Current price: $457.50 (+0.55% from signal)
 
 Action:
 ├─ Slippage too high (0.55% > 0.30% tolerance)
 ├─ Options:
 │   ├─ OPTION A: Keep partial position (0.80 ZEC)
 │   │   └─ Adjust stop-loss and target proportionally
 │   ├─ OPTION B: Close partial position immediately
 │   │   └─ If unrealized P/L is positive, take small profit
 │   └─ OPTION C: Wait for price to return (risky)
 └─ Default: Option A (keep partial, continue trade)


SCENARIO 3: Exit Partial Fill
─────────────────────────────────────────────────────────────────────────────
 Position: 2.20 ZEC
 Order: SELL 2.20 ZEC @ $461.83 LIMIT (take-profit)
 Filled: 1.50 ZEC @ $461.83
 Remaining: 0.70 ZEC
 Price now: $461.50 (dropping)

 Action:
 ├─ Partial exit is dangerous - price could reverse
 ├─ Immediately market sell remaining 0.70 ZEC
 ├─ Filled: 0.70 ZEC @ $461.35
 └─ Result: Blended exit @ $461.66 (still profitable)

 Rule: NEVER leave partial exits open - always complete immediately

═══════════════════════════════════════════════════════════════════════════
```

### Order Book Analysis Before Execution

Before placing any order, check liquidity:

```
PRE-EXECUTION LIQUIDITY CHECK
═══════════════════════════════════════════════════════════════════════════

 Signal: BUY @ $455.00

 Order Book Snapshot:
 ┌─────────────────────────────────────────────────────────────────────────┐
 │  ASKS (Sell Orders)              │  BIDS (Buy Orders)                  │
 │  ════════════════════            │  ═══════════════════                │
 │  $456.50  -  3.2 ZEC ($1,461)    │  $455.00  -  8.5 ZEC ($3,868)  ◄   │
 │  $456.20  -  5.1 ZEC ($2,329)    │  $454.80  -  12.3 ZEC ($5,597)     │
 │  $455.80  -  2.8 ZEC ($1,276)    │  $454.50  -  6.7 ZEC ($3,047)      │
 │  $455.50  -  4.5 ZEC ($2,050)    │  $454.20  -  4.2 ZEC ($1,908)      │
 │  $455.20  -  6.2 ZEC ($2,822)  ◄ │  $454.00  -  15.8 ZEC ($7,173)     │
 │  ─────────────────────────────── │  ──────────────────────────────────│
 │  Total within 0.5%: $9,938       │  Total within 0.5%: $21,593        │
 └─────────────────────────────────────────────────────────────────────────┘

 Analysis:
 ├─ Spread: $455.20 - $455.00 = $0.20 (0.04%) ✅ Good
 ├─ Bid depth (0.5%): $21,593 ✅ Above $10,000 minimum
 ├─ Ask depth (0.5%): $9,938 ⚠️ Slightly thin
 ├─ Our order size: 2.20 ZEC ($1,001) 
 ├─ Impact estimate: < 0.05% ✅ Minimal
 └─ Decision: PROCEED with execution

 If spread > 0.15% or depth < $10,000:
 ├─ Action: SKIP trade
 ├─ Log: "Poor liquidity conditions"
 └─ Wait for better conditions

═══════════════════════════════════════════════════════════════════════════
```

### Smart Order Routing

```
EXECUTION OPTIMIZATION
═══════════════════════════════════════════════════════════════════════════

 LIMIT ORDER PRICE OPTIMIZATION:
 
 For BUY orders:
 ├─ Aggressive: Best ask - 0.01% (faster fill, near market)
 ├─ Normal: Signal price (wait for price to come to us)
 └─ Passive: Best bid + 0.01% (best price, may not fill)

 For SELL orders:
 ├─ Aggressive: Best bid + 0.01% (faster fill, near market)
 ├─ Normal: Signal price (target price)
 └─ Passive: Best ask - 0.01% (best price, may not fill)

 Recommendation by Scenario:
 ┌────────────────┬───────────────┬─────────────────────────────────────┐
 │ Scenario       │ Entry Style   │ Reason                              │
 ├────────────────┼───────────────┼─────────────────────────────────────┤
 │ Range-bound    │ Passive       │ Price will come to support/resist   │
 │ Momentum       │ Normal        │ Balance between price and fill      │
 │ Breakout       │ Aggressive    │ Speed matters, accept some slippage │
 └────────────────┴───────────────┴─────────────────────────────────────┘

═══════════════════════════════════════════════════════════════════════════
```

### Execution Cost Summary

Understanding total trading costs is critical for a 1-2% target strategy:

```
COST BREAKDOWN PER TRADE
═══════════════════════════════════════════════════════════════════════════

 Trade: BUY $1,000 USDT of ZEC, target +1.5%

 ENTRY COSTS:
 ├─ Trading fee (0.1%):                    -$1.00
 ├─ Slippage (avg 0.05%):                  -$0.50
 └─ Entry total:                           -$1.50

 EXIT COSTS:
 ├─ Trading fee (0.1%):                    -$1.02  (on $1,015)
 ├─ Slippage (avg 0.03%):                  -$0.30
 └─ Exit total:                            -$1.32

 SUMMARY:
 ┌─────────────────────────────────────────────────────────────────────────┐
 │  Gross profit (1.5%):                   +$15.00                        │
 │  Total fees (0.2%):                      -$2.02                        │
 │  Total slippage (~0.08%):                -$0.80                        │
 │  ─────────────────────────────────────────────────────────────────────  │
 │  NET PROFIT:                            +$12.18  (+1.22%)              │
 └─────────────────────────────────────────────────────────────────────────┘

 Break-even calculation:
 ├─ Minimum move to break even: ~0.28% (fees + slippage)
 ├─ For 1.5% target with 1% stop-loss:
 │   ├─ Win: +1.22% net
 │   ├─ Loss: -1.28% net (including costs)
 │   └─ Required win rate for profit: > 51.2%
 └─ Current target (65% win rate) → Expected value: +0.35% per trade

═══════════════════════════════════════════════════════════════════════════
```

### CLI Configuration

```bash
# Set slippage tolerance
trade config --slippage 0.1 --breakout-slippage 0.3

# Set order timeout
trade config --limit-timeout 30 --partial-threshold 80

# Set liquidity requirements
trade config --min-liquidity 10000 --max-spread 0.15

# View execution settings
trade config --show execution

# Test execution (dry run)
trade execute --dry-run --side buy --amount 1000
```

### Error Handling

```
EXECUTION ERROR SCENARIOS
═══════════════════════════════════════════════════════════════════════════

 ERROR: Insufficient Balance
 ├─ Action: Abort trade, notify user
 └─ Message: "Cannot execute: insufficient USDT balance"

 ERROR: Order Rejected (Exchange)
 ├─ Action: Retry up to 2 times with 5s delay
 ├─ If still failing: Abort and notify
 └─ Log: Full error details for debugging

 ERROR: Network Timeout
 ├─ Action: Check order status before retrying
 ├─ If order exists: Don't duplicate
 └─ If no order: Retry with same parameters

 ERROR: Price Moved Beyond Tolerance
 ├─ Action: Cancel order, skip trade
 ├─ Notify: "Entry price moved beyond tolerance"
 └─ Wait for next signal

 ERROR: Exchange Maintenance
 ├─ Action: Pause trading, notify user
 └─ Auto-resume when exchange is back

 ERROR: Rate Limited
 ├─ Action: Wait for rate limit reset
 ├─ Queue pending orders
 └─ Execute in order when limit clears

═══════════════════════════════════════════════════════════════════════════
```

---

## Technical Requirements

### Data Collection

```
GET /api/v3/klines
- symbol: ZECUSDT
- intervals: 5m, 15m, 30m, 1h
- limit: enough candles to cover 5h window
```

### Key Binance API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /api/v3/klines` | Historical candlestick data |
| `GET /api/v3/ticker/price` | Current price |
| `GET /api/v3/depth` | Order book (for S/R validation) |
| `POST /api/v3/order` | Place orders |
| `GET /api/v3/account` | Balance and positions |

### Kline Data Structure

```json
[
  [
    1499040000000,      // Open time
    "0.01634000",       // Open
    "0.80000000",       // High
    "0.01575800",       // Low
    "0.01577100",       // Close
    "148976.11427815",  // Volume
    1499644799999,      // Close time
    "2434.19055334",    // Quote asset volume
    308,                // Number of trades
    "1756.87402397",    // Taker buy base asset volume
    "28.46694368",      // Taker buy quote asset volume
    "17928899.62484339" // Ignore
  ]
]
```

---

## Simulation Mode

The tool must support a **simulation mode** that mirrors real trading behavior without risking actual funds. This allows validation of the strategy before going live.

### Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| Initial Stake | Amount to simulate trading with | 1000 USDT or 2.5 ZEC |
| Stake Currency | Whether to denominate in USDT or ZEC | USDT |
| Execution Mode | How trades are handled (see below) | `semi-auto` |
| Timezone | User's timezone for daily reporting | `America/Sao_Paulo` |
| Include Fees | Simulate Binance trading fees | `true` (default) |
| Fee Rate | Fee percentage per trade | `0.1%` (Binance default) |
| Include Slippage | Simulate price slippage | `true` (default) |
| Slippage Range | Max random variance from signal price | `0.05%` |
| Duration | How long to run (or until manually stopped) | `24h`, `7d`, `forever` |

### Realistic Cost Simulation

To ensure simulation results closely match real trading, fees and slippage are enabled by default:

```
══════════════════════════════════════════════════════════════
 COST SIMULATION
══════════════════════════════════════════════════════════════

 Trading Fees (Binance)
 ├─ Maker fee: 0.1%
 ├─ Taker fee: 0.1%
 └─ Applied: On both BUY and SELL

 Example trade at $455:
 ├─ BUY:  $1,000.00 stake → fee $1.00 → $999.00 effective
 ├─ SELL: $1,015.00 gross → fee $1.02 → $1,013.98 received
 └─ Total fees: $2.02 (0.2% round-trip)

 Slippage Simulation
 ├─ Range: ±0.05% from signal price
 ├─ Applied: Random variance on each execution
 └─ Purpose: Simulate real-world order book conditions

 Example:
 ├─ Signal price: $455.00
 ├─ Slippage range: ±$0.23
 ├─ Actual execution: $454.85 to $455.23 (random)
 └─ Usually unfavorable (buy higher, sell lower)

══════════════════════════════════════════════════════════════
```

### Duration Control

The simulation runs until one of these conditions:

| Condition | Behavior |
|-----------|----------|
| Manual stop | User presses `Ctrl+C` or types `stop` |
| Duration reached | If configured (e.g., `--duration 7d`) |
| Loss limit hit | Circuit breaker triggers (e.g., -5% daily) |
| Forever | Runs indefinitely until manually stopped |

```bash
# Run for specific duration
trade simulate --stake 1000 --duration 48h

# Run until manually stopped
trade simulate --stake 1000 --duration forever

# Run with custom fee rate (e.g., VIP tier)
trade simulate --stake 1000 --fee-rate 0.075

# Run without slippage (optimistic)
trade simulate --stake 1000 --no-slippage
```

### Execution Modes

All three modes work identically in both **simulation** and **live** trading:

#### 1. Fully Automated (`auto`)

```
┌─────────────────────────────────────────────────────────────┐
│  Signal detected → Execute immediately → Log result         │
│                                                             │
│  [10:32:15] BUY signal: ZEC at $448.20                      │
│  [10:32:15] ✓ BOUGHT 2.23 ZEC at $448.20 (cost: $999.49)   │
│  [11:47:33] SELL signal: target reached                     │
│  [11:47:33] ✓ SOLD 2.23 ZEC at $455.12 (received: $1014.92)│
│  [11:47:33] Trade P/L: +$15.43 (+1.54%)                     │
└─────────────────────────────────────────────────────────────┘
```

#### 2. Signal-Only (`signal`)

```
┌─────────────────────────────────────────────────────────────┐
│  Signal detected → Notify user → User executes manually     │
│                                                             │
│  [10:32:15] 🔔 BUY SIGNAL                                   │
│             Asset: ZEC/USDT                                 │
│             Price: $448.20                                  │
│             Reason: Support bounce + RSI oversold           │
│             Suggested size: 2.23 ZEC ($999.49)              │
│             Stop-loss: $443.70 (-1%)                        │
│             Target: $455.12 (+1.5%)                         │
│                                                             │
│  [User executes trade manually on Binance]                  │
│  [User inputs: Bought 2.23 ZEC at $448.50]                  │
│                                                             │
│  [11:52:08] 🔔 SELL SIGNAL                                  │
│             Reason: Target price reached                    │
└─────────────────────────────────────────────────────────────┘
```

#### 3. Semi-Automated (`semi-auto`)

```
┌─────────────────────────────────────────────────────────────┐
│  Signal detected → Request confirmation → Execute if approved│
│                                                             │
│  [10:32:15] 🔔 BUY SIGNAL - AWAITING CONFIRMATION           │
│             Asset: ZEC/USDT                                 │
│             Price: $448.20                                  │
│             Reason: Support bounce + RSI oversold           │
│             Suggested size: 2.23 ZEC ($999.49)              │
│                                                             │
│             [CONFIRM] [SKIP] [MODIFY]                       │
│                                                             │
│  [10:32:22] User confirmed → Executing...                   │
│  [10:32:22] ✓ BOUGHT 2.23 ZEC at $448.35                   │
└─────────────────────────────────────────────────────────────┘
```

### Real-Time Output

During operation, the tool displays a continuous feed:

```
══════════════════════════════════════════════════════════════
 ZEC/USDT TRADING SESSION - SIMULATION MODE
 Started: 2025-11-29 08:00:00 (America/Sao_Paulo)
 Initial stake: 1,000.00 USDT | Mode: semi-auto
══════════════════════════════════════════════════════════════

[08:15:32] Analyzing... Range-bound market detected ($442-$458)
[08:15:32] Waiting for entry signal...

[09:22:14] 🔔 BUY SIGNAL @ $443.50 - Confirm? [Y/n] y
[09:22:18] ✓ BOUGHT 2.254 ZEC at $443.50 (cost: $1,000.00)

[09:45:03] Price: $447.20 | Unrealized P/L: +$8.34 (+0.83%)
[10:02:17] Price: $450.85 | Unrealized P/L: +$16.56 (+1.66%)

[10:12:44] 🔔 SELL SIGNAL @ $451.20 - Target reached - Confirm? [Y/n] y
[10:12:47] ✓ SOLD 2.254 ZEC at $451.20 (received: $1,017.00)
[10:12:47] ══ Trade Complete ══
           Profit: +$17.00 (+1.70%)
           Duration: 50m 29s
           
[10:12:47] Session P/L: +$17.00 (+1.70%)
[10:12:47] Balance: 1,017.00 USDT

[10:12:48] Analyzing... Waiting for next entry signal...
```

### Accumulated Results Dashboard

The tool provides performance metrics across multiple timeframes:

```
══════════════════════════════════════════════════════════════
 PERFORMANCE DASHBOARD
 Timezone: America/Sao_Paulo | As of: 2025-11-29 14:30:00
══════════════════════════════════════════════════════════════

 TIMEFRAME       │ TRADES │ WIN/LOSS │  P/L (USDT)  │  P/L (%)
─────────────────┼────────┼──────────┼──────────────┼──────────
 Last Hour       │    1   │   1/0    │    +$12.50   │  +1.23%
 Last 24 Hours   │    7   │   5/2    │    +$45.30   │  +4.53%
 Today (29 Nov)  │    4   │   3/1    │    +$28.70   │  +2.87%
 Yesterday       │    5   │   4/1    │    +$31.20   │  +3.12%
 Last 7 Days     │   28   │  19/9    │   +$142.80   │ +14.28%
 Last 30 Days    │   95   │  62/33   │   +$387.50   │ +38.75%
 Since Start     │  112   │  74/38   │   +$456.20   │ +45.62%
 (2025-11-01)    │        │          │              │
══════════════════════════════════════════════════════════════

 DAILY BREAKDOWN (Last 7 Days)
─────────────────────────────────────────────────────────────
 Date        │ Trades │ Win Rate │   P/L    │ Best Trade
─────────────┼────────┼──────────┼──────────┼─────────────
 2025-11-29  │    4   │   75.0%  │  +$28.70 │ +$12.50
 2025-11-28  │    5   │   80.0%  │  +$31.20 │ +$15.30
 2025-11-27  │    3   │   66.7%  │  +$18.40 │ +$11.20
 2025-11-26  │    4   │   50.0%  │   +$8.90 │  +$9.80
 2025-11-25  │    5   │   60.0%  │  +$22.10 │ +$14.60
 2025-11-24  │    4   │   75.0%  │  +$19.30 │ +$10.20
 2025-11-23  │    3   │  100.0%  │  +$14.20 │  +$8.50
══════════════════════════════════════════════════════════════

 STATISTICS
─────────────────────────────────────────────────────────────
 Overall Win Rate:      66.07% (74/112)
 Average Win:           +$9.82 (+0.98%)
 Average Loss:          -$5.14 (-0.51%)
 Largest Win:          +$22.40 (+2.24%)
 Largest Loss:         -$11.20 (-1.12%)
 Risk/Reward Ratio:     1.91:1
 Avg Trade Duration:    47 minutes
 Max Drawdown:         -$32.50 (-3.25%)
══════════════════════════════════════════════════════════════
```

### Query Commands

Users can query specific time ranges:

| Command | Description |
|---------|-------------|
| `stats` | Show full dashboard |
| `stats today` | Today's results only |
| `stats 24h` | Last 24 hours rolling |
| `stats 1h` | Last hour |
| `stats week` | Last 7 days |
| `stats month` | Last 30 days |
| `stats since 2025-11-15` | Since specific date |
| `stats 2025-11-20 to 2025-11-25` | Date range |
| `trades` | List recent trades |
| `trades today` | Today's trades detail |

### Data Persistence

Simulation data must be persisted to allow:

- Resuming sessions after tool restart
- Historical analysis and backtesting comparison
- Export to CSV/JSON for external analysis

```
Storage structure:
├── simulations/
│   ├── session_2025-11-29_08-00-00.json
│   ├── session_2025-11-28_09-30-00.json
│   └── ...
├── trades/
│   ├── 2025-11/
│   │   ├── trades_2025-11-29.json
│   │   └── ...
│   └── ...
└── config/
    └── settings.json (timezone, default stake, etc.)
```

---

## Backtesting Mode

Backtesting allows running the trading strategy against **historical data** to validate performance before risking real funds. The tool replays past market conditions as if they were happening in real-time.

### How It Works

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        BACKTESTING FLOW                                 │
└─────────────────────────────────────────────────────────────────────────┘

  1. CONFIGURE                2. FETCH DATA              3. REPLAY
  ┌──────────────┐           ┌──────────────┐          ┌──────────────┐
  │ Date range   │           │ Download all │          │ Step through │
  │ Initial stake│    ──►    │ klines from  │    ──►   │ candle by    │
  │ Speed (1x-∞) │           │ Binance API  │          │ candle       │
  │ Strategy     │           │ for range    │          │              │
  └──────────────┘           └──────────────┘          └──────────────┘
                                                              │
                                                              ▼
  6. REPORT                  5. RECORD                  4. EVALUATE
  ┌──────────────┐           ┌──────────────┐          ┌──────────────┐
  │ Generate     │           │ Log each     │          │ At each step │
  │ performance  │    ◄──    │ simulated    │    ◄──   │ run strategy │
  │ summary      │           │ trade        │          │ logic        │
  └──────────────┘           └──────────────┘          └──────────────┘
```

### Configuration

```
══════════════════════════════════════════════════════════════
 BACKTEST CONFIGURATION
══════════════════════════════════════════════════════════════

 Date Range
 ├─ Start: 2025-10-01 00:00:00
 └─ End:   2025-10-31 23:59:59

 Capital
 ├─ Initial stake: 1,000 USDT
 └─ Position sizing: 100% per trade (or specify %)

 Simulation Settings
 ├─ Include fees: Yes (0.1% per trade)
 ├─ Include slippage: Yes (0.05% random variance)
 └─ Speed: Max (instant) | 1x real-time | 10x | 100x

 Strategy Parameters
 ├─ Scenarios: All (Range-bound, Momentum, Breakout)
 ├─ Target gain: 1.5%
 ├─ Stop-loss: 1%
 └─ Analysis window: 5 hours

══════════════════════════════════════════════════════════════
```

| Parameter | Description | Options |
|-----------|-------------|---------|
| `start_date` | Beginning of backtest period | ISO date or relative (`30d ago`) |
| `end_date` | End of backtest period | ISO date or `now` |
| `initial_stake` | Starting capital | Amount in USDT or ZEC |
| `include_fees` | Simulate Binance trading fees | `true` / `false` |
| `fee_rate` | Fee percentage per trade | Default: `0.1%` |
| `include_slippage` | Simulate price slippage | `true` / `false` |
| `slippage_range` | Max slippage variance | Default: `0.05%` |
| `speed` | Replay speed | `max`, `1x`, `10x`, `100x`, `1000x` |

### Replay Process (Step-by-Step)

The backtest engine processes historical data chronologically, simulating what the tool would have "seen" at each moment:

```
══════════════════════════════════════════════════════════════
 BACKTEST: 2025-10-01 to 2025-10-31 | Speed: max
══════════════════════════════════════════════════════════════

 Fetching historical data...
 ├─ 5m klines:  8,928 candles ✓
 ├─ 15m klines: 2,976 candles ✓
 ├─ 30m klines: 1,488 candles ✓
 └─ 1h klines:    744 candles ✓

 Starting replay...

 [2025-10-01 00:00] Price: $312.40 | Analyzing...
 [2025-10-01 00:05] Price: $312.85 | No signal
 [2025-10-01 00:10] Price: $311.90 | No signal
 ...
 [2025-10-01 03:45] Price: $308.20 | Range detected: $307-$315
 [2025-10-01 04:20] Price: $307.35 | 🔔 BUY SIGNAL (support bounce)
 [2025-10-01 04:20] ✓ BOUGHT 3.25 ZEC at $307.50 (with slippage)
                    Fee: $1.00 | Cost: $1,000.38
 ...
 [2025-10-01 06:15] Price: $312.20 | Target approaching...
 [2025-10-01 06:35] Price: $312.65 | 🔔 SELL SIGNAL (target +1.5%)
 [2025-10-01 06:35] ✓ SOLD 3.25 ZEC at $312.50 (with slippage)
                    Fee: $1.02 | Received: $1,014.61
 [2025-10-01 06:35] ══ Trade #1 Complete ══
                    Gross P/L: +$16.25 (+1.63%)
                    Fees: -$2.02
                    Net P/L: +$14.23 (+1.42%)
                    Duration: 2h 15m

 Progress: ████████░░░░░░░░░░░░ 12% | Day 4 of 31
 Trades so far: 18 | Win rate: 66.7% | Net P/L: +$89.40

 [Continues until end date...]
```

### Key Concept: "Point-in-Time" Analysis

The backtest engine **only uses data that would have been available** at each moment:

```
┌─────────────────────────────────────────────────────────────┐
│ At simulated time 2025-10-15 14:30:00, the strategy can     │
│ ONLY see klines up to 14:30. It cannot "peek" at future     │
│ candles — this prevents look-ahead bias.                    │
│                                                             │
│ Timeline:                                                   │
│ ──────────────────────────────────────────────────────────  │
│ [past candles ✓ visible] [14:30 NOW] [future candles ✗]     │
│                              │                              │
│                              └─► Strategy decides here      │
│                                  based only on past data    │
└─────────────────────────────────────────────────────────────┘
```

### Speed Modes

| Mode | Behavior | Use Case |
|------|----------|----------|
| `max` | Process all candles instantly | Quick validation, parameter tuning |
| `1000x` | 1 month → ~44 minutes | Fast review with visible progress |
| `100x` | 1 month → ~7.4 hours | Detailed observation |
| `10x` | 1 month → ~3 days | Near real-time feel |
| `1x` | Real-time replay | Experience exactly as live trading |

### Backtest Output Report

After completion, generate a comprehensive report:

```
══════════════════════════════════════════════════════════════
 BACKTEST REPORT
 Period: 2025-10-01 to 2025-10-31 (31 days)
 Asset: ZEC/USDT | Initial: $1,000.00 USDT
══════════════════════════════════════════════════════════════

 SUMMARY
─────────────────────────────────────────────────────────────
 Final Balance:        $1,287.50 USDT
 Total Return:         +$287.50 (+28.75%)
 Total Trades:         94
 Winning Trades:       61 (64.89%)
 Losing Trades:        33 (35.11%)

 RETURNS
─────────────────────────────────────────────────────────────
 Gross Profit:         +$412.30
 Gross Loss:           -$98.40
 Total Fees Paid:      -$26.40
 Net Profit:           +$287.50

 RISK METRICS
─────────────────────────────────────────────────────────────
 Max Drawdown:         -$45.20 (-4.52%)
 Max Drawdown Date:    2025-10-18
 Sharpe Ratio:         1.82
 Sortino Ratio:        2.14
 Risk/Reward Ratio:    2.03:1

 TRADE STATISTICS
─────────────────────────────────────────────────────────────
 Average Win:          +$6.76 (+1.48%)
 Average Loss:         -$2.98 (-0.65%)
 Largest Win:          +$18.90 (+2.12%)
 Largest Loss:         -$9.80 (-1.08%)
 Avg Trade Duration:   1h 42m
 Longest Trade:        4h 15m
 Shortest Trade:       23m

 BY SCENARIO
─────────────────────────────────────────────────────────────
 Scenario          │ Trades │ Win Rate │ Net P/L  │ Avg P/L
───────────────────┼────────┼──────────┼──────────┼─────────
 Range-Bound       │   52   │  69.2%   │ +$178.40 │ +$3.43
 Momentum          │   31   │  61.3%   │  +$89.20 │ +$2.88
 Breakout          │   11   │  54.5%   │  +$19.90 │ +$1.81

 BY DAY OF WEEK
─────────────────────────────────────────────────────────────
 Day        │ Trades │ Win Rate │ Net P/L
────────────┼────────┼──────────┼─────────
 Monday     │   14   │  71.4%   │  +$52.30
 Tuesday    │   15   │  60.0%   │  +$38.90
 Wednesday  │   13   │  69.2%   │  +$45.20
 Thursday   │   14   │  57.1%   │  +$32.10
 Friday     │   12   │  66.7%   │  +$41.50
 Saturday   │   13   │  61.5%   │  +$39.80
 Sunday     │   13   │  69.2%   │  +$37.70

 BY HOUR OF DAY (Top 5 performing hours)
─────────────────────────────────────────────────────────────
 Hour (UTC) │ Trades │ Win Rate │ Net P/L
────────────┼────────┼──────────┼─────────
 14:00      │    8   │  87.5%   │  +$38.20
 09:00      │    7   │  71.4%   │  +$29.40
 16:00      │    6   │  83.3%   │  +$27.80
 03:00      │    5   │  80.0%   │  +$22.10
 21:00      │    6   │  66.7%   │  +$19.90

 EQUITY CURVE
─────────────────────────────────────────────────────────────
 $1,300 │                                          ╭──
 $1,250 │                                    ╭─────╯
 $1,200 │                              ╭─────╯
 $1,150 │                    ╭────╮╭───╯
 $1,100 │              ╭─────╯    ╰╯
 $1,050 │        ╭─────╯
 $1,000 │────────╯
        └─────────────────────────────────────────────────
         Oct 1    Oct 8    Oct 15   Oct 22   Oct 29

══════════════════════════════════════════════════════════════
```

### CLI Commands

```bash
# Basic backtest
trade backtest --start 2025-10-01 --end 2025-10-31

# With specific stake
trade backtest --start 2025-10-01 --end 2025-10-31 --stake 5000

# Without fees (optimistic view)
trade backtest --start 2025-10-01 --end 2025-10-31 --no-fees

# Slow replay to observe
trade backtest --start 2025-10-15 --end 2025-10-16 --speed 100x

# Quick parameter testing
trade backtest --start 2025-09-01 --end 2025-10-31 --speed max --target 2.0 --stoploss 0.8

# Export results
trade backtest --start 2025-10-01 --end 2025-10-31 --export results.json
```

### Parameter Optimization (Advanced)

Run multiple backtests with varying parameters to find optimal settings:

```
══════════════════════════════════════════════════════════════
 PARAMETER OPTIMIZATION
 Testing 36 combinations...
══════════════════════════════════════════════════════════════

 Target % │ Stop % │ Trades │ Win Rate │ Net Return │ Sharpe
──────────┼────────┼────────┼──────────┼────────────┼────────
   1.0%   │  0.5%  │  142   │  58.5%   │   +18.2%   │  1.24
   1.0%   │  0.8%  │  128   │  62.5%   │   +21.4%   │  1.45
   1.0%   │  1.0%  │  118   │  66.1%   │   +23.8%   │  1.58
   1.5%   │  0.5%  │  104   │  52.9%   │   +14.2%   │  1.02
   1.5%   │  0.8%  │   98   │  58.2%   │   +22.1%   │  1.51
 ► 1.5%   │  1.0%  │   94   │  64.9%   │   +28.8%   │  1.82  ◄ BEST
   1.5%   │  1.2%  │   89   │  68.5%   │   +27.2%   │  1.74
   2.0%   │  0.8%  │   72   │  51.4%   │   +15.8%   │  1.12
   2.0%   │  1.0%  │   68   │  55.9%   │   +19.4%   │  1.38
   2.0%   │  1.2%  │   64   │  59.4%   │   +21.6%   │  1.52

 Recommended: Target 1.5%, Stop-loss 1.0%
══════════════════════════════════════════════════════════════
```

### Backtest vs Simulation vs Live

These three modes form a **validation pipeline** — each serves a distinct purpose:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      VALIDATION PIPELINE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   BACKTEST              SIMULATION              LIVE                    │
│   ════════              ══════════              ════                    │
│   Historical data       Real-time data          Real-time data          │
│   Fake money            Fake money              Real money              │
│   Fast (adjustable)     Real-time only          Real-time only          │
│                                                                         │
│   "Would this have      "Does this work         "Let's make             │
│    worked in the         right now?"             money!"                │
│    past?"                                                               │
│                                                                         │
│        │                      │                      │                  │
│        ▼                      ▼                      ▼                  │
│   ┌─────────┐           ┌─────────┐           ┌─────────┐              │
│   │ Validate│    ──►    │ Confirm │    ──►    │ Execute │              │
│   │ Strategy│           │ Live    │           │ Real    │              │
│   │ Logic   │           │ Behavior│           │ Trades  │              │
│   └─────────┘           └─────────┘           └─────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

| Aspect | Backtest | Simulation | Live |
|--------|----------|------------|------|
| **Data source** | Historical (downloaded) | Real-time (Binance WS/API) | Real-time (Binance WS/API) |
| **Money at risk** | None | None | Real funds |
| **Speed** | Adjustable (max → 1x) | Real-time only | Real-time only |
| **Fees & slippage** | Simulated | Simulated | Real |
| **Order execution** | Instant (assumed fill) | Instant (assumed fill) | May fail / partial fill |
| **Purpose** | Strategy validation on past data | Final check on live conditions | Actual profit/loss |
| **Duration** | Minutes (at max speed) | Days/weeks | Ongoing |
| **When to use** | First — test the strategy | Second — verify in real market | Third — after confidence built |

**Key distinction:**
- **Backtest** = "Time machine" — replay the past at any speed
- **Simulation** = "Paper trading" — real market, fake money, real-time

### Recommended Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  1. BACKTEST (Historical)                                   │
│     └─► Run against 3-6 months of data                     │
│     └─► Tune parameters until consistent profitability     │
│     └─► Minimum: 60% win rate, positive Sharpe ratio       │
│                              │                              │
│                              ▼                              │
│  2. SIMULATE (Live data, fake money)                        │
│     └─► Run for 1-2 weeks minimum                          │
│     └─► Verify backtest results hold in real conditions    │
│     └─► Check for execution issues, timing problems        │
│                              │                              │
│                              ▼                              │
│  3. LIVE (Real money)                                       │
│     └─► Start with small stake (10-20% of intended)        │
│     └─► Scale up gradually as confidence builds            │
│     └─► Monitor and adjust                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Monitoring & Notifications

The tool provides real-time monitoring through **two interfaces** (CLI and Web UI) plus **Telegram notifications** for alerts when away from the screen.

### CLI Dashboard

The primary interface for running and monitoring the tool:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ZEC TRADER v1.0                                    2025-11-29 14:32:15 UTC-3│
│ Mode: SIMULATION | Execution: semi-auto | Running: 4h 32m                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CURRENT STATUS                          MARKET ANALYSIS                    │
│  ══════════════                          ═══════════════                    │
│  Price:    $456.80 (+0.42%)              Regime: Range-bound                │
│  Position: 2.19 ZEC ($1,000.40)          Range:  $448 - $462                │
│  Entry:    $456.80                       Trend:  Neutral                    │
│  Target:   $463.65 (+1.5%)               RSI:    52.3                       │
│  Stop:     $452.23 (-1.0%)               Volume: Normal                     │
│  P/L:      $0.00 (0.00%)                                                    │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  SESSION PERFORMANCE                     TODAY (Nov 29)                     │
│  ═══════════════════                     ══════════════                     │
│  Trades:    7                            Trades:    4                       │
│  Win/Loss:  5/2 (71.4%)                  Win/Loss:  3/1 (75.0%)             │
│  Gross P/L: +$48.20                      Gross P/L: +$31.50                 │
│  Fees:      -$6.84                       Fees:      -$4.12                  │
│  Net P/L:   +$41.36 (+4.14%)             Net P/L:   +$27.38 (+2.74%)        │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  RECENT ACTIVITY                                                            │
│  ═══════════════                                                            │
│  [14:28:03] Price: $457.20 | Unrealized: +$0.88 (+0.09%)                   │
│  [14:15:44] ✓ BOUGHT 2.19 ZEC at $456.80 | Awaiting target...              │
│  [14:15:41] 🔔 BUY SIGNAL @ $456.50 - Confirmed                            │
│  [13:42:18] ✓ SOLD 2.18 ZEC at $461.30 | P/L: +$9.82 (+0.98%)              │
│  [12:58:55] ✓ BOUGHT 2.18 ZEC at $452.10 | Trade #6 opened                 │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  COMMANDS: [S]tats | [T]rades | [P]ause | [R]esume | [Q]uit | [H]elp       │
└─────────────────────────────────────────────────────────────────────────────┘
```

**CLI Features:**

| Feature | Description |
|---------|-------------|
| Live price updates | Refreshes every few seconds |
| Position tracking | Current holdings, entry, target, stop, unrealized P/L |
| Market analysis | Current regime, support/resistance, indicators |
| Session stats | Running totals since start |
| Activity log | Scrolling feed of recent events |
| Keyboard commands | Quick access to stats, trades, pause/resume |

### Web UI Dashboard

A browser-based interface for monitoring from any device:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  🔵 ZEC TRADER                                     ⚙️ Settings  👤 Account  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────┐  ┌─────────────────────────────────────────┐  │
│  │  ZEC/USDT               │  │              PRICE CHART                │  │
│  │  $456.80                │  │  $462 ┤         ╭──╮                    │  │
│  │  ▲ +0.42% (+$1.92)      │  │  $458 ┤    ╭───╯  ╰─╮  ╭──             │  │
│  │                         │  │  $454 ┤───╯         ╰──╯               │  │
│  │  24h High: $463.20      │  │  $450 ┤                                 │  │
│  │  24h Low:  $448.50      │  │       └────────────────────────────────  │  │
│  │  Volume:   $2.4M        │  │        10:00   11:00   12:00   13:00    │  │
│  └─────────────────────────┘  └─────────────────────────────────────────┘  │
│                                                                             │
│  ┌─────────────────────────┐  ┌─────────────────────────────────────────┐  │
│  │  CURRENT POSITION       │  │  PERFORMANCE                            │  │
│  │  ━━━━━━━━━━━━━━━━━━━━   │  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │  │
│  │  Status: IN TRADE       │  │                                         │  │
│  │  Size:   2.19 ZEC       │  │  Session    +$41.36  (+4.14%)  ████████ │  │
│  │  Entry:  $456.80        │  │  Today      +$27.38  (+2.74%)  █████    │  │
│  │  Current: $456.80       │  │  This Week  +$89.20  (+8.92%)  █████████│  │
│  │                         │  │  This Month +$287.50 (+28.75%) █████████│  │
│  │  Target: $463.65 (+1.5%)│  │                                         │  │
│  │  Stop:   $452.23 (-1.0%)│  │  Win Rate: 71.4%  (5W / 2L)             │  │
│  │                         │  │                                         │  │
│  │  [CLOSE POSITION]       │  │  [VIEW FULL STATS]                      │  │
│  └─────────────────────────┘  └─────────────────────────────────────────┘  │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  RECENT TRADES                                              [View All]│ │
│  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │ │
│  │  #7  14:15  BUY   2.19 ZEC @ $456.80  →  IN PROGRESS    --           │ │
│  │  #6  12:58  SELL  2.18 ZEC @ $461.30  ←  13:42          +$9.82  ✓    │ │
│  │  #5  11:20  SELL  2.20 ZEC @ $454.20  ←  11:58          +$7.45  ✓    │ │
│  │  #4  09:45  SELL  2.17 ZEC @ $449.80  ←  10:32          -$4.20  ✗    │ │
│  │  #3  08:12  SELL  2.19 ZEC @ $458.90  ←  09:01          +$11.30 ✓    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Web UI Features:**

| Feature | Description |
|---------|-------------|
| Responsive design | Works on desktop, tablet, mobile |
| Live charts | Price chart with entry/exit markers |
| Position management | View and manually close positions |
| Performance graphs | Equity curve, daily P/L bars |
| Trade history | Filterable, sortable trade log |
| Settings panel | Adjust parameters without CLI |
| Multi-session | Monitor from multiple devices |

### Telegram Notifications

Real-time alerts sent to your Telegram for critical events:

```
┌─────────────────────────────────────────────────────────────┐
│  🤖 ZEC Trader Bot                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 🔔 BUY SIGNAL                           14:15:41    │   │
│  │                                                     │   │
│  │ Asset: ZEC/USDT                                     │   │
│  │ Price: $456.50                                      │   │
│  │ Reason: Support bounce + RSI oversold               │   │
│  │                                                     │   │
│  │ Target: $463.35 (+1.5%)                             │   │
│  │ Stop: $451.94 (-1.0%)                               │   │
│  │                                                     │   │
│  │ Mode: semi-auto                                     │   │
│  │ ⏳ Awaiting confirmation...                         │   │
│  │                                                     │   │
│  │ [✅ CONFIRM]  [❌ SKIP]                             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ✅ TRADE OPENED                         14:15:44    │   │
│  │                                                     │   │
│  │ BOUGHT 2.19 ZEC at $456.80                          │   │
│  │ Cost: $1,000.40 (incl. $1.00 fee)                   │   │
│  │                                                     │   │
│  │ Now watching for exit signal...                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 💰 TRADE CLOSED                         13:42:18    │   │
│  │                                                     │   │
│  │ SOLD 2.18 ZEC at $461.30                            │   │
│  │ Duration: 43m 23s                                   │   │
│  │                                                     │   │
│  │ Gross P/L: +$11.04 (+1.10%)                         │   │
│  │ Fees: -$1.22                                        │   │
│  │ Net P/L: +$9.82 (+0.98%) ✅                         │   │
│  │                                                     │   │
│  │ Session total: +$41.36 (+4.14%)                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Telegram Notification Types:**

| Event | Notification | Interactive? |
|-------|--------------|--------------|
| Buy signal | Alert with price, reason, target/stop | ✅ Confirm/Skip buttons (semi-auto) |
| Sell signal | Alert with price, reason | ✅ Confirm/Skip buttons (semi-auto) |
| Trade opened | Confirmation with entry details | No |
| Trade closed | Summary with P/L | No |
| Target hit | Profit notification 💰 | No |
| Stop-loss hit | Loss notification ⚠️ | No |
| Daily summary | End-of-day report | No |
| Circuit breaker | Warning when limits hit 🚨 | No |
| Error/Issue | System alerts | No |

**Telegram Commands:**

| Command | Description |
|---------|-------------|
| `/status` | Current position and market status |
| `/stats` | Performance summary |
| `/stats today` | Today's performance |
| `/trades` | Recent trade list |
| `/pause` | Pause trading |
| `/resume` | Resume trading |
| `/help` | List all commands |

### Notification Configuration

```yaml
# config/notifications.yaml

telegram:
  enabled: true
  bot_token: "YOUR_BOT_TOKEN"
  chat_id: "YOUR_CHAT_ID"
  
  # What to notify
  events:
    buy_signal: true
    sell_signal: true
    trade_opened: true
    trade_closed: true
    daily_summary: true
    circuit_breaker: true
    errors: true
  
  # Quiet hours (no notifications except errors)
  quiet_hours:
    enabled: false
    start: "23:00"
    end: "07:00"
    timezone: "America/Sao_Paulo"
  
  # Summary schedule
  daily_summary_time: "20:00"  # Local time
```

---

## Open Questions

1. **Trading Mode** ✅ DEFINED
   - [x] Fully automated execution
   - [x] Signal-only (manual execution)
   - [x] Semi-automated (confirm before execute)
   - All three modes available in both simulation and live

2. **Capital & Risk** ✅ DEFINED
   - [x] Starting capital amount → Configurable via Web UI / CLI
   - [x] Max % risk per trade → Configurable via Web UI / CLI
   - [x] Daily loss limit → Configurable via Web UI / CLI

3. **Execution Details** ✅ DEFINED
   - [x] Market orders vs limit orders → Hybrid approach (see Execution Strategy section)
   - [x] How to handle partial fills → Timeout + retry mechanism
   - [x] Slippage tolerance → 0.1% default, max 0.2%, configurable

4. **Monitoring** ✅ DEFINED
   - [x] Real-time dashboard needed? → Both CLI and Web UI
   - [x] Notification channels → Telegram
   - [x] Trade logging and analytics ✅ (included in simulation mode)

5. **Backtesting** ✅ DEFINED
   - [x] Historical period to backtest (configurable date range)
   - [x] Speed modes (max, 1000x, 100x, 10x, 1x)
   - [x] Parameter optimization support
   - [ ] Success criteria before live trading?
   - [ ] Minimum win rate threshold? (suggested: 60%)
   - [ ] Minimum number of simulated trades before going live?
   - [ ] How many months of backtest data required?

6. **Additional Indicators** ✅ DEFINED
   - [x] Volume analysis → Yes, with relative volume and OBV
   - [x] RSI confirmation → Yes, including divergence detection
   - [x] Order book depth analysis → Yes, for S/R validation
   - [x] Additional: VWAP, Bollinger Bands, EMA, ATR, Stochastic RSI

7. **Simulation Mode** ✅ DEFINED
   - [x] Simulate trading fees? → Yes, 0.1% maker/taker (configurable)
   - [x] Simulate slippage? → Yes, ±0.05% random variance (configurable)
   - [x] How long to run? → User-defined duration or manual stop anytime
   - [x] Replay mode with historical data? → Handled by Backtesting Mode

---

## Next Steps

1. **Validate hypothesis** - Manually review ZEC charts to confirm patterns exist
2. **Define risk parameters** - Answer open questions about capital/risk
3. **Build data collection** - Fetch and store kline data
4. **Implement pattern detection** - Code the scenario identification logic
5. **Backtest** - Run against historical data
6. **Paper trade** - Test with fake money on live data
7. **Go live** - Start with minimal capital

---

## Notes

*Add observations, learnings, and refinements here as the project evolves.*

