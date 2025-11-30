# Crypto Trading Tool - Project Tasks

## Overview

This document breaks down the project into phases and actionable tasks. Each task includes estimated effort, dependencies, and acceptance criteria.

---

## Task Status Legend

| Status | Meaning |
|--------|---------|
| ⬜ | Not started |
| 🔄 | In progress |
| ✅ | Completed |
| ⏸️ | Blocked |
| 🚫 | Cancelled |

---

## Phase 0: Project Setup

**Goal:** Set up development environment and project structure.

### P0.1 - Repository & Environment Setup

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P0.1.1 | Create GitHub repository | 0.5h | ⬜ | - |
| P0.1.2 | Set up Go project with go mod | 1h | ⬜ | P0.1.1 |
| P0.1.3 | Set up Vue 3 project with Vite | 1h | ⬜ | P0.1.1 |
| P0.1.4 | Create Docker Compose configuration | 2h | ⬜ | P0.1.2, P0.1.3 |
| P0.1.5 | Set up PostgreSQL + TimescaleDB | 1h | ⬜ | P0.1.4 |
| P0.1.6 | Set up Redis | 0.5h | ⬜ | P0.1.4 |
| P0.1.7 | Create database migrations (golang-migrate) | 2h | ⬜ | P0.1.5 |
| P0.1.8 | Configure linting (golangci-lint + ESLint) | 1h | ⬜ | P0.1.2, P0.1.3 |
| P0.1.9 | Set up CI/CD pipeline (GitHub Actions) | 2h | ⬜ | P0.1.8 |
| P0.1.10 | Create development documentation (README) | 1h | ⬜ | P0.1.4 |
| P0.1.11 | Set up Makefile for common commands | 1h | ⬜ | P0.1.2 |

**Subtotal: ~13 hours**

### P0.2 - Binance Integration Setup

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P0.2.1 | Create Binance API account & generate keys | 0.5h | ⬜ | - |
| P0.2.2 | Set up testnet account for development | 0.5h | ⬜ | P0.2.1 |
| P0.2.3 | Create Binance client wrapper (using official binance-connector-go) | 2h | ⬜ | P0.1.2 |
| P0.2.4 | Implement API key configuration (viper) | 1h | ⬜ | P0.2.3 |
| P0.2.5 | Add rate limiting handling | 2h | ⬜ | P0.2.3 |
| P0.2.6 | Write unit tests for Binance client | 2h | ⬜ | P0.2.3 |

**Subtotal: ~8 hours**

---

## Phase 1: Data Collection

**Goal:** Collect and store historical and real-time market data.

### P1.1 - Historical Data Collection

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P1.1.1 | Implement klines fetcher (REST API) | 3h | ⬜ | P0.2.3 |
| P1.1.2 | Create kline data model (Go struct) | 1h | ⬜ | P0.1.2 |
| P1.1.3 | Implement database storage for klines (pgx) | 2h | ⬜ | P0.1.7 |
| P1.1.4 | Add batch insert optimization | 2h | ⬜ | P1.1.3 |
| P1.1.5 | Implement historical data backfill command (cobra) | 3h | ⬜ | P1.1.1, P1.1.3 |
| P1.1.6 | Add progress tracking for backfill | 1h | ⬜ | P1.1.5 |
| P1.1.7 | Implement data validation & gap detection | 2h | ⬜ | P1.1.3 |
| P1.1.8 | Add retry logic for failed requests | 1h | ⬜ | P1.1.1 |
| P1.1.9 | Write tests for historical data collection | 2h | ⬜ | P1.1.5 |

**Acceptance Criteria:**
- Can fetch 6 months of kline data for ZEC/USDT
- Supports all required intervals: 5m, 15m, 30m, 1h
- Data is stored in TimescaleDB with proper indexing
- Can resume interrupted backfills
- Handles API rate limits gracefully

**Subtotal: ~17 hours**

### P1.2 - Real-Time Data Collection

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P1.2.1 | Implement Binance WebSocket client | 4h | ⬜ | P0.2.3 |
| P1.2.2 | Add kline stream subscription | 2h | ⬜ | P1.2.1 |
| P1.2.3 | Add ticker stream subscription | 1h | ⬜ | P1.2.1 |
| P1.2.4 | Add order book stream subscription | 2h | ⬜ | P1.2.1 |
| P1.2.5 | Implement connection management (reconnect) | 2h | ⬜ | P1.2.1 |
| P1.2.6 | Store real-time klines to database | 2h | ⬜ | P1.2.2, P1.1.3 |
| P1.2.7 | Publish real-time data to Redis | 2h | ⬜ | P1.2.2, P0.1.6 |
| P1.2.8 | Implement Redis pub/sub for price updates | 2h | ⬜ | P1.2.7 |
| P1.2.9 | Create data collector service (background) | 3h | ⬜ | P1.2.6, P1.2.7 |
| P1.2.10 | Add health checks and monitoring | 2h | ⬜ | P1.2.9 |
| P1.2.11 | Write tests for real-time collection | 2h | ⬜ | P1.2.9 |

**Acceptance Criteria:**
- WebSocket connection is stable 24/7
- Automatic reconnection on disconnect
- Real-time klines match REST API data
- Order book depth available for liquidity checks
- Data latency < 100ms from Binance

**Subtotal: ~24 hours**

### P1.3 - Data Management CLI

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P1.3.1 | Set up Cobra CLI framework | 1h | ⬜ | P0.1.2 |
| P1.3.2 | Implement `data backfill` command | 2h | ⬜ | P1.1.5, P1.3.1 |
| P1.3.3 | Implement `data status` command | 1h | ⬜ | P1.3.1 |
| P1.3.4 | Implement `data gaps` command | 1h | ⬜ | P1.1.7, P1.3.1 |
| P1.3.5 | Implement `data export` command | 2h | ⬜ | P1.3.1 |
| P1.3.6 | Add pretty output formatting (lipgloss/termenv) | 1h | ⬜ | P1.3.1 |

**Subtotal: ~8 hours**

---

## Phase 2: Technical Analysis

**Goal:** Implement all technical indicators and signal generation.

### P2.1 - Core Indicators

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P2.1.1 | Implement RSI indicator (or use github.com/cinar/indicator) | 2h | ⬜ | P1.1.3 |
| P2.1.2 | Implement RSI divergence detection | 3h | ⬜ | P2.1.1 |
| P2.1.3 | Implement Stochastic RSI | 2h | ⬜ | P2.1.1 |
| P2.1.4 | Implement MACD | 2h | ⬜ | P1.1.3 |
| P2.1.5 | Implement EMA (8, 21, 55) | 1h | ⬜ | P1.1.3 |
| P2.1.6 | Implement Bollinger Bands | 2h | ⬜ | P1.1.3 |
| P2.1.7 | Implement BB squeeze detection | 2h | ⬜ | P2.1.6 |
| P2.1.8 | Implement ATR | 1h | ⬜ | P1.1.3 |
| P2.1.9 | Implement VWAP | 2h | ⬜ | P1.1.3 |
| P2.1.10 | Write unit tests for all indicators | 4h | ⬜ | P2.1.1-9 |

**Note:** Consider using `github.com/cinar/indicator` for base calculations and adding custom logic on top.

**Subtotal: ~21 hours**

### P2.2 - Volume Analysis

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P2.2.1 | Implement Relative Volume (RVOL) | 1h | ⬜ | P1.1.3 |
| P2.2.2 | Implement On-Balance Volume (OBV) | 2h | ⬜ | P1.1.3 |
| P2.2.3 | Implement OBV divergence detection | 2h | ⬜ | P2.2.2 |
| P2.2.4 | Implement Volume Delta | 2h | ⬜ | P1.2.4 |
| P2.2.5 | Write unit tests for volume indicators | 2h | ⬜ | P2.2.1-4 |

**Subtotal: ~9 hours**

### P2.3 - Order Book Analysis

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P2.3.1 | Implement bid/ask imbalance calculation | 2h | ⬜ | P1.2.4 |
| P2.3.2 | Implement support/resistance wall detection | 3h | ⬜ | P1.2.4 |
| P2.3.3 | Implement spread calculation | 1h | ⬜ | P1.2.4 |
| P2.3.4 | Implement liquidity depth check | 2h | ⬜ | P1.2.4 |
| P2.3.5 | Write unit tests for order book analysis | 2h | ⬜ | P2.3.1-4 |

**Subtotal: ~10 hours**

### P2.4 - Pattern Detection

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P2.4.1 | Implement support/resistance level finder | 4h | ⬜ | P1.1.3 |
| P2.4.2 | Implement range-bound detection | 3h | ⬜ | P2.4.1 |
| P2.4.3 | Implement trend detection (higher highs/lows) | 3h | ⬜ | P1.1.3 |
| P2.4.4 | Implement momentum scenario detection | 2h | ⬜ | P2.4.3 |
| P2.4.5 | Implement breakout detection | 3h | ⬜ | P2.4.1, P2.1.7 |
| P2.4.6 | Write tests for pattern detection | 3h | ⬜ | P2.4.1-5 |

**Subtotal: ~18 hours**

### P2.5 - Signal Generation

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P2.5.1 | Create signal data model | 1h | ⬜ | P0.1.2 |
| P2.5.2 | Implement confluence scoring engine | 4h | ⬜ | P2.1, P2.2, P2.3 |
| P2.5.3 | Implement multi-timeframe confirmation | 3h | ⬜ | P2.5.2 |
| P2.5.4 | Implement signal generator service | 4h | ⬜ | P2.4, P2.5.2 |
| P2.5.5 | Add signal filtering by confluence score | 2h | ⬜ | P2.5.4 |
| P2.5.6 | Implement signal storage (database) | 2h | ⬜ | P2.5.4, P0.1.7 |
| P2.5.7 | Implement signal publishing (Redis) | 2h | ⬜ | P2.5.4, P0.1.6 |
| P2.5.8 | Write integration tests for signals | 3h | ⬜ | P2.5.4 |

**Subtotal: ~21 hours**

---

## Phase 3: Trading Engine

**Goal:** Implement order execution and position management.

### P3.1 - Order Management

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P3.1.1 | Implement order data model | 1h | ⬜ | P0.1.2 |
| P3.1.2 | Implement market order execution | 3h | ⬜ | P0.2.3 |
| P3.1.3 | Implement limit order execution | 3h | ⬜ | P0.2.3 |
| P3.1.4 | Implement order status tracking | 2h | ⬜ | P3.1.2, P3.1.3 |
| P3.1.5 | Implement partial fill handling | 3h | ⬜ | P3.1.4 |
| P3.1.6 | Implement order timeout & retry logic | 3h | ⬜ | P3.1.3 |
| P3.1.7 | Implement OCO order support | 2h | ⬜ | P3.1.2, P3.1.3 |
| P3.1.8 | Implement order cancellation | 1h | ⬜ | P3.1.2 |
| P3.1.9 | Add slippage calculation & tracking | 2h | ⬜ | P3.1.4 |
| P3.1.10 | Write tests for order management | 4h | ⬜ | P3.1.1-9 |

**Subtotal: ~24 hours**

### P3.2 - Position Management

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P3.2.1 | Implement position data model | 1h | ⬜ | P0.1.2 |
| P3.2.2 | Implement position tracking | 2h | ⬜ | P3.1.4 |
| P3.2.3 | Implement take-profit placement | 2h | ⬜ | P3.2.2, P3.1.3 |
| P3.2.4 | Implement stop-loss placement | 2h | ⬜ | P3.2.2, P3.1.2 |
| P3.2.5 | Implement position closing | 2h | ⬜ | P3.2.2 |
| P3.2.6 | Implement P&L calculation | 2h | ⬜ | P3.2.5 |
| P3.2.7 | Implement position persistence (DB) | 2h | ⬜ | P3.2.2, P0.1.7 |
| P3.2.8 | Write tests for position management | 3h | ⬜ | P3.2.1-7 |

**Subtotal: ~16 hours**

### P3.3 - Risk Management

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P3.3.1 | Implement position size calculator | 3h | ⬜ | P2.1.8 |
| P3.3.2 | Implement risk-based sizing mode | 2h | ⬜ | P3.3.1 |
| P3.3.3 | Implement daily loss limit tracking | 2h | ⬜ | P3.2.6 |
| P3.3.4 | Implement consecutive loss tracking | 1h | ⬜ | P3.2.6 |
| P3.3.5 | Implement circuit breaker logic | 3h | ⬜ | P3.3.3, P3.3.4 |
| P3.3.6 | Implement max position limit check | 1h | ⬜ | P3.2.2 |
| P3.3.7 | Implement liquidity check before order | 2h | ⬜ | P2.3.4 |
| P3.3.8 | Write tests for risk management | 3h | ⬜ | P3.3.1-7 |

**Subtotal: ~17 hours**

### P3.4 - Trading Engine Core

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P3.4.1 | Implement trading engine service | 4h | ⬜ | P3.1, P3.2, P3.3 |
| P3.4.2 | Implement signal listener (Redis sub) | 2h | ⬜ | P3.4.1, P2.5.7 |
| P3.4.3 | Implement auto execution mode | 3h | ⬜ | P3.4.1 |
| P3.4.4 | Implement semi-auto execution mode | 3h | ⬜ | P3.4.1 |
| P3.4.5 | Implement signal-only mode | 2h | ⬜ | P3.4.1 |
| P3.4.6 | Implement trade logging (DB) | 2h | ⬜ | P3.4.1, P0.1.7 |
| P3.4.7 | Add engine health monitoring | 2h | ⬜ | P3.4.1 |
| P3.4.8 | Write integration tests for engine | 4h | ⬜ | P3.4.1-7 |

**Subtotal: ~22 hours**

---

## Phase 4: Simulation & Backtesting

**Goal:** Implement simulation and backtesting capabilities.

### P4.1 - Simulation Mode

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P4.1.1 | Implement virtual order execution | 3h | ⬜ | P3.1 |
| P4.1.2 | Implement fee simulation | 1h | ⬜ | P4.1.1 |
| P4.1.3 | Implement slippage simulation | 2h | ⬜ | P4.1.1 |
| P4.1.4 | Implement virtual position tracking | 2h | ⬜ | P4.1.1 |
| P4.1.5 | Implement simulation session management | 3h | ⬜ | P4.1.4 |
| P4.1.6 | Add real-time P&L tracking | 2h | ⬜ | P4.1.4 |
| P4.1.7 | Implement simulation state persistence | 2h | ⬜ | P4.1.5 |
| P4.1.8 | Write tests for simulation mode | 3h | ⬜ | P4.1.1-7 |

**Subtotal: ~18 hours**

### P4.2 - Backtesting Engine

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P4.2.1 | Implement backtest configuration | 2h | ⬜ | P0.1.2 |
| P4.2.2 | Implement historical data loader | 2h | ⬜ | P1.1.3 |
| P4.2.3 | Implement time-series replay engine | 4h | ⬜ | P4.2.2 |
| P4.2.4 | Implement point-in-time indicator calc | 3h | ⬜ | P4.2.3, P2.1 |
| P4.2.5 | Implement virtual trading in backtest | 3h | ⬜ | P4.2.3, P4.1.1 |
| P4.2.6 | Implement speed control (1x to max) | 2h | ⬜ | P4.2.3 |
| P4.2.7 | Implement progress tracking | 1h | ⬜ | P4.2.3 |
| P4.2.8 | Write tests for backtest engine | 3h | ⬜ | P4.2.1-7 |

**Subtotal: ~20 hours**

### P4.3 - Backtest Reporting

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P4.3.1 | Implement trade log generation | 2h | ⬜ | P4.2.5 |
| P4.3.2 | Implement performance metrics calc | 3h | ⬜ | P4.3.1 |
| P4.3.3 | Implement Sharpe/Sortino ratio calc | 2h | ⬜ | P4.3.2 |
| P4.3.4 | Implement drawdown calculation | 2h | ⬜ | P4.3.2 |
| P4.3.5 | Implement equity curve generation | 2h | ⬜ | P4.3.2 |
| P4.3.6 | Implement report formatting (CLI) | 2h | ⬜ | P4.3.2 |
| P4.3.7 | Implement JSON/CSV export | 2h | ⬜ | P4.3.2 |
| P4.3.8 | Implement scenario breakdown report | 2h | ⬜ | P4.3.1 |

**Subtotal: ~17 hours**

### P4.4 - Parameter Optimization

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P4.4.1 | Implement parameter grid generator | 2h | ⬜ | P4.2 |
| P4.4.2 | Implement multi-backtest runner | 3h | ⬜ | P4.2, P4.4.1 |
| P4.4.3 | Implement parallel execution | 3h | ⬜ | P4.4.2 |
| P4.4.4 | Implement results comparison | 2h | ⬜ | P4.4.2, P4.3.2 |
| P4.4.5 | Implement best parameters selection | 2h | ⬜ | P4.4.4 |
| P4.4.6 | Write tests for optimization | 2h | ⬜ | P4.4.1-5 |

**Subtotal: ~14 hours**

---

## Phase 5: API & WebSocket Server

**Goal:** Build REST API and WebSocket server for frontend.

### P5.1 - REST API

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P5.1.1 | Set up Gin/Fiber application structure | 2h | ⬜ | P0.1.2 |
| P5.1.2 | Implement health check endpoint | 0.5h | ⬜ | P5.1.1 |
| P5.1.3 | Implement trading endpoints (start/stop/status) | 3h | ⬜ | P3.4 |
| P5.1.4 | Implement position endpoints | 2h | ⬜ | P3.2 |
| P5.1.5 | Implement trade history endpoints | 2h | ⬜ | P3.4.6 |
| P5.1.6 | Implement signal endpoints | 2h | ⬜ | P2.5.6 |
| P5.1.7 | Implement configuration endpoints | 2h | ⬜ | P0.1.7 |
| P5.1.8 | Implement statistics endpoints | 3h | ⬜ | P4.3.2 |
| P5.1.9 | Implement backtest endpoints | 3h | ⬜ | P4.2 |
| P5.1.10 | Add API documentation (Swagger/OpenAPI) | 1h | ⬜ | P5.1.1-9 |
| P5.1.11 | Write API tests | 4h | ⬜ | P5.1.1-9 |

**Subtotal: ~24.5 hours**

### P5.2 - WebSocket Server

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P5.2.1 | Set up WebSocket endpoint | 2h | ⬜ | P5.1.1 |
| P5.2.2 | Implement connection management | 2h | ⬜ | P5.2.1 |
| P5.2.3 | Implement price stream | 2h | ⬜ | P5.2.1, P1.2.8 |
| P5.2.4 | Implement signal stream | 2h | ⬜ | P5.2.1, P2.5.7 |
| P5.2.5 | Implement trade updates stream | 2h | ⬜ | P5.2.1 |
| P5.2.6 | Implement position updates stream | 2h | ⬜ | P5.2.1 |
| P5.2.7 | Add heartbeat/ping-pong | 1h | ⬜ | P5.2.1 |
| P5.2.8 | Write WebSocket tests | 2h | ⬜ | P5.2.1-7 |

**Subtotal: ~15 hours**

---

## Phase 6: CLI Application

**Goal:** Build comprehensive CLI for all operations.

### P6.1 - Core CLI Commands

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P6.1.1 | Set up Cobra CLI application | 1h | ⬜ | P0.1.2 |
| P6.1.2 | Implement `trade start` command | 2h | ⬜ | P3.4 |
| P6.1.3 | Implement `trade stop` command | 1h | ⬜ | P3.4 |
| P6.1.4 | Implement `trade status` command | 2h | ⬜ | P3.4 |
| P6.1.5 | Implement `trade pause/resume` commands | 1h | ⬜ | P3.4 |
| P6.1.6 | Implement `simulate` command | 2h | ⬜ | P4.1 |
| P6.1.7 | Implement `backtest` command | 3h | ⬜ | P4.2 |
| P6.1.8 | Implement `config` commands | 2h | ⬜ | P0.1.7 |
| P6.1.9 | Implement `stats` commands | 2h | ⬜ | P4.3.2 |
| P6.1.10 | Add color/formatting output (lipgloss) | 2h | ⬜ | P6.1.1-9 |

**Subtotal: ~18 hours**

### P6.2 - Interactive Dashboard

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P6.2.1 | Implement live CLI dashboard (bubbletea/tview) | 4h | ⬜ | P6.1.1 |
| P6.2.2 | Add real-time price display | 2h | ⬜ | P6.2.1, P1.2 |
| P6.2.3 | Add position display | 2h | ⬜ | P6.2.1, P3.2 |
| P6.2.4 | Add performance stats display | 2h | ⬜ | P6.2.1 |
| P6.2.5 | Add activity log display | 2h | ⬜ | P6.2.1 |
| P6.2.6 | Add keyboard shortcuts | 2h | ⬜ | P6.2.1 |

**Subtotal: ~14 hours**

---

## Phase 7: Web UI

**Goal:** Build Vue 3 web dashboard.

### P7.1 - UI Foundation

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P7.1.1 | Set up Vue 3 + Vite + TypeScript | 2h | ⬜ | P0.1.3 |
| P7.1.2 | Configure Tailwind CSS | 1h | ⬜ | P7.1.1 |
| P7.1.3 | Set up Vue Router | 1h | ⬜ | P7.1.1 |
| P7.1.4 | Set up Pinia stores | 2h | ⬜ | P7.1.1 |
| P7.1.5 | Create base component library | 4h | ⬜ | P7.1.2 |
| P7.1.6 | Set up API service (Axios) | 2h | ⬜ | P7.1.1, P5.1 |
| P7.1.7 | Set up WebSocket service | 2h | ⬜ | P7.1.1, P5.2 |
| P7.1.8 | Implement responsive layout | 3h | ⬜ | P7.1.5 |

**Subtotal: ~17 hours**

### P7.2 - Dashboard Page

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P7.2.1 | Implement dashboard layout | 2h | ⬜ | P7.1.8 |
| P7.2.2 | Implement price ticker component | 2h | ⬜ | P7.1.7 |
| P7.2.3 | Implement candlestick chart | 4h | ⬜ | P7.1.1 |
| P7.2.4 | Implement position card | 2h | ⬜ | P7.1.5 |
| P7.2.5 | Implement performance cards | 2h | ⬜ | P7.1.5 |
| P7.2.6 | Implement activity feed | 2h | ⬜ | P7.1.7 |
| P7.2.7 | Implement signal alerts | 2h | ⬜ | P7.1.7 |

**Subtotal: ~16 hours**

### P7.3 - Trading Page

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P7.3.1 | Implement trading controls | 3h | ⬜ | P7.1.6 |
| P7.3.2 | Implement trade confirmation modal | 2h | ⬜ | P7.1.5 |
| P7.3.3 | Implement position management UI | 3h | ⬜ | P7.1.6 |
| P7.3.4 | Implement trade history table | 3h | ⬜ | P7.1.6 |
| P7.3.5 | Implement indicator display panel | 3h | ⬜ | P7.1.7 |

**Subtotal: ~14 hours**

### P7.4 - Settings Page

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P7.4.1 | Implement settings layout | 2h | ⬜ | P7.1.8 |
| P7.4.2 | Implement capital & risk form | 3h | ⬜ | P7.1.6 |
| P7.4.3 | Implement execution settings form | 2h | ⬜ | P7.1.6 |
| P7.4.4 | Implement indicator settings form | 2h | ⬜ | P7.1.6 |
| P7.4.5 | Implement notification settings form | 2h | ⬜ | P7.1.6 |
| P7.4.6 | Add form validation | 2h | ⬜ | P7.4.2-5 |

**Subtotal: ~13 hours**

### P7.5 - Backtest Page

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P7.5.1 | Implement backtest configuration form | 3h | ⬜ | P7.1.6 |
| P7.5.2 | Implement backtest progress display | 2h | ⬜ | P7.1.7 |
| P7.5.3 | Implement results display | 4h | ⬜ | P7.1.5 |
| P7.5.4 | Implement equity curve chart | 3h | ⬜ | P7.1.1 |
| P7.5.5 | Implement trade list display | 2h | ⬜ | P7.1.5 |

**Subtotal: ~14 hours**

---

## Phase 8: Telegram Bot

**Goal:** Implement Telegram notifications and commands.

### P8.1 - Bot Setup

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P8.1.1 | Create Telegram bot (BotFather) | 0.5h | ⬜ | - |
| P8.1.2 | Set up telebot (gopkg.in/telebot.v3) | 1h | ⬜ | P0.1.2 |
| P8.1.3 | Implement bot initialization | 2h | ⬜ | P8.1.2 |
| P8.1.4 | Implement user authentication | 2h | ⬜ | P8.1.3 |

**Subtotal: ~5.5 hours**

### P8.2 - Notifications

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P8.2.1 | Implement signal notifications | 2h | ⬜ | P8.1.3, P2.5.7 |
| P8.2.2 | Implement trade notifications | 2h | ⬜ | P8.1.3, P3.4 |
| P8.2.3 | Implement interactive confirm/skip buttons | 3h | ⬜ | P8.2.1 |
| P8.2.4 | Implement daily summary notification | 2h | ⬜ | P8.1.3 |
| P8.2.5 | Implement circuit breaker alerts | 1h | ⬜ | P8.1.3, P3.3.5 |
| P8.2.6 | Implement quiet hours handling | 1h | ⬜ | P8.2.1-5 |

**Subtotal: ~11 hours**

### P8.3 - Commands

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P8.3.1 | Implement `/status` command | 1h | ⬜ | P8.1.3 |
| P8.3.2 | Implement `/stats` command | 2h | ⬜ | P8.1.3 |
| P8.3.3 | Implement `/trades` command | 1h | ⬜ | P8.1.3 |
| P8.3.4 | Implement `/pause` and `/resume` commands | 1h | ⬜ | P8.1.3, P3.4 |
| P8.3.5 | Implement `/help` command | 0.5h | ⬜ | P8.1.3 |

**Subtotal: ~5.5 hours**

---

## Phase 9: Testing & Documentation

**Goal:** Comprehensive testing and documentation.

### P9.1 - Testing

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P9.1.1 | Set up Go test configuration | 1h | ⬜ | P0.1.2 |
| P9.1.2 | Create test fixtures and factories | 3h | ⬜ | P9.1.1 |
| P9.1.3 | Write integration tests for trading flow | 6h | ⬜ | P3.4 |
| P9.1.4 | Write E2E tests for API | 4h | ⬜ | P5.1 |
| P9.1.5 | Write E2E tests for CLI | 3h | ⬜ | P6.1 |
| P9.1.6 | Set up frontend testing (Vitest) | 2h | ⬜ | P7.1 |
| P9.1.7 | Write frontend component tests | 4h | ⬜ | P9.1.6 |
| P9.1.8 | Set up code coverage reporting | 1h | ⬜ | P9.1.1 |

**Subtotal: ~24 hours**

### P9.2 - Documentation

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P9.2.1 | Write installation guide | 2h | ⬜ | P0.1 |
| P9.2.2 | Write configuration guide | 2h | ⬜ | P0.1.7 |
| P9.2.3 | Write CLI usage guide | 2h | ⬜ | P6.1 |
| P9.2.4 | Write API documentation | 2h | ⬜ | P5.1.10 |
| P9.2.5 | Write backtesting guide | 2h | ⬜ | P4.2 |
| P9.2.6 | Write trading strategy guide | 2h | ⬜ | - |
| P9.2.7 | Create architecture diagrams | 2h | ⬜ | - |

**Subtotal: ~14 hours**

---

## Phase 10: Deployment & Operations

**Goal:** Production deployment and monitoring.

### P10.1 - Deployment

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P10.1.1 | Create production Docker images | 2h | ⬜ | P0.1.4 |
| P10.1.2 | Set up production database | 2h | ⬜ | P0.1.5 |
| P10.1.3 | Set up production Redis | 1h | ⬜ | P0.1.6 |
| P10.1.4 | Configure SSL/TLS | 2h | ⬜ | P10.1.1 |
| P10.1.5 | Set up reverse proxy (Nginx/Traefik) | 2h | ⬜ | P10.1.1 |
| P10.1.6 | Configure secrets management | 2h | ⬜ | P10.1.1 |
| P10.1.7 | Create deployment scripts | 2h | ⬜ | P10.1.1-6 |

**Subtotal: ~13 hours**

### P10.2 - Monitoring & Logging

| ID | Task | Effort | Status | Dependencies |
|----|------|--------|--------|--------------|
| P10.2.1 | Set up structured logging (zap) | 2h | ⬜ | P0.1.2 |
| P10.2.2 | Set up log aggregation | 3h | ⬜ | P10.2.1 |
| P10.2.3 | Set up application metrics (prometheus) | 3h | ⬜ | P0.1.2 |
| P10.2.4 | Create Grafana dashboards | 4h | ⬜ | P10.2.3 |
| P10.2.5 | Set up alerting | 2h | ⬜ | P10.2.3 |

**Subtotal: ~14 hours**

---

## Summary

### Effort by Phase

| Phase | Description | Effort (hours) |
|-------|-------------|----------------|
| P0 | Project Setup | 21h |
| P1 | Data Collection | 49h |
| P2 | Technical Analysis | 79h |
| P3 | Trading Engine | 79h |
| P4 | Simulation & Backtesting | 69h |
| P5 | API & WebSocket Server | 39.5h |
| P6 | CLI Application | 32h |
| P7 | Web UI | 74h |
| P8 | Telegram Bot | 22h |
| P9 | Testing & Documentation | 38h |
| P10 | Deployment & Operations | 27h |
| **TOTAL** | | **~529.5 hours** |

### Recommended Implementation Order

```
Phase 0: Project Setup (Foundation)
    │
    ▼
Phase 1: Data Collection (Get data flowing first)
    │
    ▼
Phase 2: Technical Analysis (Build analysis capabilities)
    │
    ├──────────────────────┐
    ▼                      ▼
Phase 4: Backtesting    Phase 3: Trading Engine
(Validate strategy)     (Build execution)
    │                      │
    └──────────┬───────────┘
               ▼
Phase 6: CLI (Primary interface first)
    │
    ├─────────────────────┐
    ▼                     ▼
Phase 5: API          Phase 8: Telegram
(Enable Web UI)       (Notifications)
    │
    ▼
Phase 7: Web UI (Rich interface)
    │
    ▼
Phase 9: Testing & Documentation
    │
    ▼
Phase 10: Deployment
```

### MVP (Minimum Viable Product)

For a working MVP, focus on these phases first:

| Phase | Essential Tasks | Effort |
|-------|-----------------|--------|
| P0 | All | 20h |
| P1 | P1.1, P1.2 | 41h |
| P2 | P2.1, P2.4, P2.5 | 60h |
| P3 | P3.1, P3.2, P3.3, P3.4 | 79h |
| P4 | P4.1 (Simulation only) | 18h |
| P6 | P6.1 (CLI commands) | 18h |

**MVP Total: ~236 hours** (Approximately 6-8 weeks of full-time work)

---

## Task Tracking Template

When working on tasks, update status and add notes:

```
### Task: P1.1.1 - Implement klines fetcher (REST API)

**Status:** 🔄 In progress
**Started:** 2025-11-29
**Completed:** -

**Notes:**
- Using official binance-connector-go SDK
- Need to handle pagination for large date ranges
- Rate limit: 1200 requests/minute

**Blockers:**
- None

**Code Location:**
- `internal/data/collector/historical.go`
```
