# Crypto Trading Tool - Reprioritized Tasks

## Priority Principles

1. **Backtest ASAP** - Get historical data collection working first, then backtest engine
2. **Real-time Simulation** - Enable simulated trading with live data
3. **Easy Wins First** - Quick, high-value tasks before complex ones
4. **UI/Telegram Last** - Defer frontend and notifications to the end

---

## Phase Overview (New Order)

| Phase | Description | Effort | Priority |
|-------|-------------|--------|----------|
| **A** | Project Setup (Minimal) | ~12h | 🔴 Critical Path |
| **B** | Historical Data Collection | ~17h | 🔴 Critical Path |
| **C** | Core Indicators (Minimal for Backtest) | ~25h | 🔴 Critical Path |
| **D** | Backtesting Engine | ~37h | 🔴 Critical Path |
| **E** | Real-Time Data Collection | ~24h | 🟡 High |
| **F** | Simulation Mode (Real-Time) | ~18h | 🟡 High |
| **G** | Full Technical Analysis | ~33h | 🟢 Medium |
| **H** | Trading Engine (Live) | ~79h | 🟢 Medium |
| **I** | CLI Application | ~32h | 🟢 Medium |
| **J** | API & WebSocket Server | ~39.5h | 🔵 Low |
| **K** | Web UI | ~74h | 🔵 Low |
| **L** | Telegram Bot | ~22h | 🔵 Low |

**Backtest MVP: ~91 hours** (Phases A-D)
**Real-Time Simulation MVP: ~133 hours** (Phases A-F)

---

## Phase A: Project Setup (Minimal)

**Goal:** Minimal setup to start building. Skip CI/CD, linting, docs for now.

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| A.1 | Create GitHub repository | 0.5h | ⬜ | - |
| A.2 | Set up Go project with go mod | 1h | ⬜ | A.1 |
| A.3 | Create Docker Compose (PostgreSQL + TimescaleDB + Redis) | 2h | ⬜ | A.2 |
| A.4 | Create database migrations for klines table | 2h | ⬜ | A.3 |
| A.5 | Create Binance API account & get keys | 0.5h | ⬜ | - |
| A.6 | Create Binance client wrapper (binance-connector-go) | 2h | ⬜ | A.2 |
| A.7 | Implement API key configuration (viper) | 1h | ⬜ | A.6 |
| A.8 | Add rate limiting handling | 2h | ⬜ | A.6 |
| A.9 | Set up Makefile for common commands | 1h | ⬜ | A.2 |

**Subtotal: ~12 hours**

**Acceptance Criteria:**
- Go project with modules initialized
- Docker Compose runs PostgreSQL + TimescaleDB + Redis
- Binance client can make authenticated requests
- Basic Makefile with `make run`, `make test`, `make docker-up`

---

## Phase B: Historical Data Collection

**Goal:** Fetch and store historical kline data for backtesting.

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| B.1 | Create kline data model (Go struct) | 1h | ⬜ | A.2 |
| B.2 | Implement klines fetcher (REST API) | 3h | ⬜ | A.6 |
| B.3 | Implement database storage for klines (pgx) | 2h | ⬜ | A.4, B.1 |
| B.4 | Add batch insert optimization | 2h | ⬜ | B.3 |
| B.5 | Implement historical data backfill command (cobra) | 3h | ⬜ | B.2, B.3 |
| B.6 | Add progress tracking for backfill | 1h | ⬜ | B.5 |
| B.7 | Implement data validation & gap detection | 2h | ⬜ | B.3 |
| B.8 | Add retry logic for failed requests | 1h | ⬜ | B.2 |
| B.9 | Write basic tests for data collection | 2h | ⬜ | B.5 |

**Subtotal: ~17 hours**

**Acceptance Criteria:**
- Can run `./tool data backfill --symbol ZECUSDT --interval 5m --days 180`
- Data stored in TimescaleDB with proper indexing
- Supports 5m, 15m, 30m, 1h intervals
- Can resume interrupted backfills
- Handles API rate limits gracefully

---

## Phase C: Core Indicators (Minimal for Backtest)

**Goal:** Implement essential indicators needed for backtesting the 3 scenarios.

### C.1 - Essential Indicators

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| C.1.1 | Integrate github.com/cinar/indicator library | 1h | ⬜ | A.2 |
| C.1.2 | Implement RSI (14) wrapper | 1h | ⬜ | C.1.1 |
| C.1.3 | Implement EMA (8, 21, 55) | 1h | ⬜ | C.1.1 |
| C.1.4 | Implement Bollinger Bands (20, 2) | 1h | ⬜ | C.1.1 |
| C.1.5 | Implement ATR (14) | 1h | ⬜ | C.1.1 |
| C.1.6 | Implement RVOL (Relative Volume) | 1h | ⬜ | B.3 |

**Subtotal: ~6 hours**

### C.2 - Pattern Detection (Essential)

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| C.2.1 | Implement support/resistance level finder | 4h | ⬜ | B.3 |
| C.2.2 | Implement range-bound detection | 3h | ⬜ | C.2.1 |
| C.2.3 | Implement trend detection (higher highs/lows) | 3h | ⬜ | B.3 |
| C.2.4 | Implement breakout detection | 3h | ⬜ | C.2.1 |

**Subtotal: ~13 hours**

### C.3 - Signal Generation (Basic)

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| C.3.1 | Create signal data model | 1h | ⬜ | A.2 |
| C.3.2 | Implement basic confluence scoring | 3h | ⬜ | C.1, C.2 |
| C.3.3 | Implement signal generator (for backtest) | 2h | ⬜ | C.3.2 |

**Subtotal: ~6 hours**

**Phase C Total: ~25 hours**

**Acceptance Criteria:**
- RSI, EMA, BB, ATR calculations match reference values
- Support/resistance levels identified from kline data
- Range-bound, trend, and breakout patterns detected
- Signals generated with confluence scores

---

## Phase D: Backtesting Engine

**Goal:** Complete backtesting capability with reporting.

### D.1 - Core Backtest Engine

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| D.1.1 | Implement backtest configuration model | 2h | ⬜ | A.2 |
| D.1.2 | Implement historical data loader | 2h | ⬜ | B.3 |
| D.1.3 | Implement time-series replay engine | 4h | ⬜ | D.1.2 |
| D.1.4 | Implement point-in-time indicator calculation | 3h | ⬜ | D.1.3, C.1 |
| D.1.5 | Implement virtual order execution | 3h | ⬜ | D.1.3 |
| D.1.6 | Implement fee simulation (0.1% maker/taker) | 1h | ⬜ | D.1.5 |
| D.1.7 | Implement slippage simulation | 2h | ⬜ | D.1.5 |
| D.1.8 | Implement virtual position tracking | 2h | ⬜ | D.1.5 |
| D.1.9 | Implement speed control (1x to max) | 2h | ⬜ | D.1.3 |

**Subtotal: ~21 hours**

### D.2 - Backtest Reporting

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| D.2.1 | Implement trade log generation | 2h | ⬜ | D.1.5 |
| D.2.2 | Implement performance metrics (win rate, avg profit, etc.) | 3h | ⬜ | D.2.1 |
| D.2.3 | Implement Sharpe/Sortino ratio calculation | 2h | ⬜ | D.2.2 |
| D.2.4 | Implement drawdown calculation | 2h | ⬜ | D.2.2 |
| D.2.5 | Implement equity curve generation | 2h | ⬜ | D.2.2 |
| D.2.6 | Implement CLI report formatting | 2h | ⬜ | D.2.2 |
| D.2.7 | Implement JSON/CSV export | 2h | ⬜ | D.2.2 |

**Subtotal: ~15 hours**

### D.3 - Backtest CLI

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| D.3.1 | Implement `backtest run` command | 3h | ⬜ | D.1, D.2 |
| D.3.2 | Add pretty output with lipgloss | 1h | ⬜ | D.3.1 |

**Subtotal: ~4 hours**

**Phase D Total: ~40 hours** (reduced from original estimate - focusing on essentials)

**Acceptance Criteria:**
- Can run `./tool backtest --start 2025-06-01 --end 2025-11-01 --capital 1000`
- Backtests all 3 scenarios: range-bound, momentum, breakout
- Generates trade log with entry/exit prices, P&L
- Calculates win rate, total return, max drawdown, Sharpe ratio
- Exports results to JSON/CSV
- CLI shows formatted report

---

## 🎯 BACKTEST MVP COMPLETE HERE (~94 hours)

After Phase D, you have a working backtester. You can:
- Fetch 6 months of historical data
- Run backtests on the 3 trading scenarios
- See performance metrics and trade logs
- Export results for analysis

---

## Phase E: Real-Time Data Collection

**Goal:** Stream live market data from Binance.

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| E.1 | Implement Binance WebSocket client | 4h | ⬜ | A.6 |
| E.2 | Add kline stream subscription | 2h | ⬜ | E.1 |
| E.3 | Add ticker stream subscription | 1h | ⬜ | E.1 |
| E.4 | Add order book stream subscription | 2h | ⬜ | E.1 |
| E.5 | Implement connection management (reconnect) | 2h | ⬜ | E.1 |
| E.6 | Store real-time klines to database | 2h | ⬜ | E.2, B.3 |
| E.7 | Publish real-time data to Redis | 2h | ⬜ | E.2, A.3 |
| E.8 | Implement Redis pub/sub for price updates | 2h | ⬜ | E.7 |
| E.9 | Create data collector service (background) | 3h | ⬜ | E.6, E.7 |
| E.10 | Add health checks | 2h | ⬜ | E.9 |
| E.11 | Write tests | 2h | ⬜ | E.9 |

**Subtotal: ~24 hours**

**Acceptance Criteria:**
- WebSocket connection stable 24/7
- Automatic reconnection on disconnect
- Real-time klines match REST API data
- Data available via Redis pub/sub
- Service runs as background process

---

## Phase F: Simulation Mode (Real-Time)

**Goal:** Paper trading with live data.

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| F.1 | Implement virtual order execution (live prices) | 3h | ⬜ | E.2 |
| F.2 | Implement fee simulation | 1h | ⬜ | F.1 |
| F.3 | Implement slippage simulation | 2h | ⬜ | F.1 |
| F.4 | Implement virtual position tracking | 2h | ⬜ | F.1 |
| F.5 | Implement simulation session management | 3h | ⬜ | F.4 |
| F.6 | Add real-time P&L tracking | 2h | ⬜ | F.4 |
| F.7 | Implement simulation state persistence | 2h | ⬜ | F.5 |
| F.8 | Implement `simulate` CLI command | 2h | ⬜ | F.5, C.3 |
| F.9 | Write tests | 3h | ⬜ | F.1-7 |

**Subtotal: ~20 hours**

**Acceptance Criteria:**
- Can run `./tool simulate --capital 1000`
- Executes virtual trades based on live signals
- Tracks P&L in real-time
- Persists simulation state across restarts
- Shows live performance in CLI

---

## 🎯 REAL-TIME SIMULATION MVP COMPLETE HERE (~138 hours total)

After Phase F, you have:
- Backtesting on historical data
- Paper trading with live market data
- Performance tracking and reporting

---

## Phase G: Full Technical Analysis

**Goal:** Complete all indicators and analysis features.

### G.1 - Additional Indicators

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| G.1.1 | Implement RSI divergence detection | 3h | ⬜ | C.1.2 |
| G.1.2 | Implement Stochastic RSI | 2h | ⬜ | C.1.1 |
| G.1.3 | Implement MACD | 2h | ⬜ | C.1.1 |
| G.1.4 | Implement BB squeeze detection | 2h | ⬜ | C.1.4 |
| G.1.5 | Implement VWAP | 2h | ⬜ | B.3 |
| G.1.6 | Write tests for all indicators | 4h | ⬜ | G.1.1-5 |

**Subtotal: ~15 hours**

### G.2 - Volume Analysis

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| G.2.1 | Implement OBV (On-Balance Volume) | 2h | ⬜ | B.3 |
| G.2.2 | Implement OBV divergence | 2h | ⬜ | G.2.1 |
| G.2.3 | Implement Volume Delta | 2h | ⬜ | E.4 |
| G.2.4 | Write tests | 2h | ⬜ | G.2.1-3 |

**Subtotal: ~8 hours**

### G.3 - Order Book Analysis

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| G.3.1 | Implement bid/ask imbalance | 2h | ⬜ | E.4 |
| G.3.2 | Implement support/resistance wall detection | 3h | ⬜ | E.4 |
| G.3.3 | Implement spread calculation | 1h | ⬜ | E.4 |
| G.3.4 | Implement liquidity depth check | 2h | ⬜ | E.4 |
| G.3.5 | Write tests | 2h | ⬜ | G.3.1-4 |

**Subtotal: ~10 hours**

**Phase G Total: ~33 hours**

---

## Phase H: Trading Engine (Live)

**Goal:** Real order execution on Binance.

*(Tasks from original P3 - Order Management, Position Management, Risk Management, Trading Engine Core)*

**Subtotal: ~79 hours**

---

## Phase I: CLI Application (Full)

**Goal:** Complete CLI with all commands and interactive dashboard.

*(Tasks from original P6 - Core CLI Commands, Interactive Dashboard)*

**Subtotal: ~32 hours**

---

## Phase J: API & WebSocket Server

**Goal:** REST API and WebSocket for frontend.

*(Tasks from original P5)*

**Subtotal: ~39.5 hours**

---

## Phase K: Web UI

**Goal:** Vue 3 web dashboard.

*(Tasks from original P7)*

**Subtotal: ~74 hours**

---

## Phase L: Telegram Bot

**Goal:** Notifications and commands via Telegram.

*(Tasks from original P8)*

**Subtotal: ~22 hours**

---

## Summary: Fastest Path to Backtest

```
Week 1-2: Phase A + B (29h)
├─ Project setup
├─ Historical data collection
└─ 6 months of klines stored

Week 3-4: Phase C + D (65h)
├─ Core indicators
├─ Pattern detection
├─ Backtest engine
└─ 🎯 BACKTEST WORKING

Week 5-6: Phase E + F (44h)
├─ Real-time data streaming
├─ Simulation mode
└─ 🎯 PAPER TRADING WORKING
```

## Quick Wins (< 2 hours each)

These tasks provide immediate value with minimal effort:

| Task | Effort | Value |
|------|--------|-------|
| B.1 - Kline data model | 1h | Foundation for everything |
| C.1.1 - Integrate indicator library | 1h | Unlock all indicators |
| C.1.2-5 - RSI/EMA/BB/ATR wrappers | 1h each | Core analysis |
| D.1.6 - Fee simulation | 1h | Realistic backtest |
| B.6 - Progress tracking | 1h | Better UX |
| A.9 - Makefile | 1h | Dev productivity |

## Deferred (Do Last)

| Category | Why Defer |
|----------|-----------|
| CI/CD (P0.1.9) | Not needed for local dev |
| Linting (P0.1.8) | Nice-to-have |
| Documentation (P0.1.10) | Write after stable |
| Web UI (Phase K) | CLI first |
| Telegram (Phase L) | CLI first |
| Parameter Optimization (P4.4) | After basic backtest works |

---

## Recommended Next Actions

1. **Start Phase A** - Get Docker running with PostgreSQL + TimescaleDB
2. **Create Binance testnet account** - Get API keys
3. **Implement data backfill** - Fetch 6 months of ZEC/USDT klines
4. **Run first backtest** - Even with basic indicators

The goal is to have a working backtest loop ASAP, then iterate to improve accuracy.
