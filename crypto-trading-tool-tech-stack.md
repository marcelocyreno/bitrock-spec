# Crypto Trading Tool - Tech Stack

## Overview

This document defines the technology stack for building the ZEC/USDT trading tool. The stack is chosen to balance **performance**, **reliability**, **real-time capabilities**, and **developer familiarity**.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              SYSTEM ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────────────────────────┐   │
│  │   Web UI    │     │     CLI     │     │         Telegram Bot            │   │
│  │   (Vue 3)   │     │    (Go)     │     │            (Go)                 │   │
│  └──────┬──────┘     └──────┬──────┘     └───────────────┬─────────────────┘   │
│         │                   │                            │                      │
│         └───────────────────┼────────────────────────────┘                      │
│                             │                                                   │
│                             ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                      API SERVER (Go + Gin/Fiber)                        │   │
│  │                    REST + WebSocket endpoints                           │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                             │                                                   │
│         ┌───────────────────┼───────────────────┐                              │
│         ▼                   ▼                   ▼                              │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                       │
│  │  Trading    │     │  Analysis   │     │   Data      │                       │
│  │  Engine     │     │   Engine    │     │  Collector  │                       │
│  └──────┬──────┘     └──────┬──────┘     └──────┬──────┘                       │
│         │                   │                   │                              │
│         └───────────────────┼───────────────────┘                              │
│                             │                                                   │
│                             ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                              Redis                                       │   │
│  │            (Cache, Pub/Sub, Real-time State, Rate Limiting)             │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                             │                                                   │
│                             ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    PostgreSQL + TimescaleDB                              │   │
│  │              (Klines, Trades, Config, Historical Data)                  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                             │                                                   │
│                             ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        Binance API                                       │   │
│  │                  (REST + WebSocket Streams)                             │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Backend: Go

### Why Go?

| Factor | Go | Python |
|--------|-----|--------|
| **Official Binance SDK** | ✅ binance-connector-go | ✅ python-binance |
| **Concurrency** | ⭐⭐⭐⭐⭐ Native goroutines | ⭐⭐⭐ asyncio |
| **Performance** | ⭐⭐⭐⭐⭐ Excellent | ⭐⭐⭐ Sufficient |
| **Deployment** | ⭐⭐⭐⭐⭐ Single binary | ⭐⭐ venv/dependencies |
| **Type Safety** | ⭐⭐⭐⭐⭐ Compile-time | ⭐⭐ Runtime |
| **Memory/CPU** | ⭐⭐⭐⭐⭐ Low footprint | ⭐⭐⭐ Higher |
| **24/7 Service** | ⭐⭐⭐⭐⭐ Built for it | ⭐⭐⭐ Works |
| **Trading Libraries** | ⭐⭐⭐ go-talib, techan | ⭐⭐⭐⭐⭐ pandas-ta |

**Recommendation: Go**

For a 24/7 trading service handling WebSocket streams, REST API, signal processing, and order execution concurrently, Go's native concurrency model (goroutines) and deployment simplicity (single binary) make it the better choice. The official Binance SDK (`binance-connector-go`) provides full API coverage for spot trading.

### Go Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             GO BACKEND STACK                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CORE                              │  VERSION    │  PURPOSE                 │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Go                                │  1.22+      │  Runtime                 │
│  Gin or Fiber                      │  latest     │  HTTP framework          │
│  gorilla/websocket                 │  latest     │  WebSocket server        │
│                                                                             │
│  BINANCE INTEGRATION               │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  binance-connector-go              │  latest     │  Official Binance SDK    │
│  (github.com/binance/binance-connector-go)       │  REST + WebSocket        │
│                                                                             │
│  TECHNICAL ANALYSIS                │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  go-talib                          │  latest     │  TA-Lib bindings         │
│  (github.com/markcheno/go-talib)                 │  RSI, MACD, BB, etc.     │
│  OR                                                                         │
│  indicator                         │  latest     │  Pure Go indicators      │
│  (github.com/cinar/indicator)                    │  No CGO dependency       │
│                                                                             │
│  DATABASE                          │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  pgx                               │  v5         │  PostgreSQL driver       │
│  (github.com/jackc/pgx/v5)                       │  High performance        │
│  sqlx                              │  latest     │  SQL extensions          │
│  go-redis                          │  v9         │  Redis client            │
│  (github.com/redis/go-redis/v9)                  │  Pub/Sub, caching        │
│                                                                             │
│  UTILITIES                         │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  telebot                           │  v3         │  Telegram bot            │
│  (gopkg.in/telebot.v3)                           │  Notifications           │
│  decimal                           │  latest     │  Precise decimals        │
│  (github.com/shopspring/decimal)                 │  Financial calculations  │
│  zap                               │  latest     │  Structured logging      │
│  (go.uber.org/zap)                               │  High performance        │
│  viper                             │  latest     │  Configuration           │
│  (github.com/spf13/viper)                        │  Env, YAML, flags        │
│  cobra                             │  latest     │  CLI framework           │
│  (github.com/spf13/cobra)                        │  Commands & flags        │
│                                                                             │
│  TESTING                           │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  testify                           │  latest     │  Assertions & mocks      │
│  (github.com/stretchr/testify)                   │                          │
│  go test                           │  built-in   │  Test runner             │
│  go-sqlmock                        │  latest     │  SQL mocking             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Go Libraries Explained

#### Official Binance SDK

```go
import binance_connector "github.com/binance/binance-connector-go"

// Initialize client
client := binance_connector.NewClient(apiKey, secretKey)

// Or with testnet
client := binance_connector.NewClient(apiKey, secretKey, "https://testnet.binance.vision")

// Create order
order, err := client.NewCreateOrderService().
    Symbol("ZECUSDT").
    Side("BUY").
    Type("LIMIT").
    TimeInForce("GTC").
    Quantity(1.0).
    Price(455.00).
    Do(context.Background())

// WebSocket streams
wsClient := binance_connector.NewWebsocketStreamClient(false)
doneCh, stopCh, err := wsClient.WsKlineServe("ZECUSDT", "5m", klineHandler, errHandler)
```

#### Technical Indicators (Pure Go - No CGO)

```go
import "github.com/cinar/indicator"

// RSI
rsi := indicator.Rsi(closes, 14)

// MACD
macd, signal, histogram := indicator.Macd(closes)

// Bollinger Bands
upper, middle, lower := indicator.BollingerBands(closes, 20, 2)

// EMA
ema8 := indicator.Ema(closes, 8)
ema21 := indicator.Ema(closes, 21)
```

#### Decimal for Financial Calculations

```go
import "github.com/shopspring/decimal"

// Never use float64 for money!
price := decimal.NewFromFloat(455.50)
quantity := decimal.NewFromFloat(2.2)
fee := decimal.NewFromFloat(0.001)

total := price.Mul(quantity)
feeAmount := total.Mul(fee)
netTotal := total.Sub(feeAmount)
```

### Project Structure

```
zec-trader/
├── cmd/
│   ├── api/                      # API server entry point
│   │   └── main.go
│   ├── trader/                   # Trading engine entry point
│   │   └── main.go
│   ├── collector/                # Data collector entry point
│   │   └── main.go
│   └── cli/                      # CLI entry point
│       └── main.go
│
├── internal/
│   ├── api/                      # HTTP API
│   │   ├── server.go             # Server setup
│   │   ├── routes.go             # Route definitions
│   │   ├── handlers/
│   │   │   ├── trading.go        # Trading endpoints
│   │   │   ├── analysis.go       # Analysis endpoints
│   │   │   ├── config.go         # Configuration endpoints
│   │   │   └── websocket.go      # WebSocket handlers
│   │   └── middleware/
│   │       ├── auth.go
│   │       └── ratelimit.go
│   │
│   ├── core/                     # Core business logic
│   │   ├── engine/
│   │   │   ├── trading.go        # Trading engine
│   │   │   ├── signal.go         # Signal generator
│   │   │   └── risk.go           # Risk manager
│   │   ├── analysis/
│   │   │   ├── analyzer.go       # Market analyzer
│   │   │   ├── patterns.go       # Pattern detection
│   │   │   └── confluence.go     # Confluence scoring
│   │   └── position/
│   │       ├── manager.go        # Position management
│   │       └── calculator.go     # P&L calculations
│   │
│   ├── indicators/               # Technical indicators
│   │   ├── rsi.go
│   │   ├── macd.go
│   │   ├── bollinger.go
│   │   ├── ema.go
│   │   ├── atr.go
│   │   ├── volume.go
│   │   └── indicators.go         # Indicator interface
│   │
│   ├── data/                     # Data layer
│   │   ├── collector/
│   │   │   ├── historical.go     # Historical data fetch
│   │   │   └── realtime.go       # Real-time WebSocket
│   │   ├── repository/
│   │   │   ├── kline.go          # Kline storage
│   │   │   ├── trade.go          # Trade storage
│   │   │   ├── signal.go         # Signal storage
│   │   │   └── config.go         # Config storage
│   │   └── cache/
│   │       └── redis.go          # Redis caching
│   │
│   ├── binance/                  # Binance integration
│   │   ├── client.go             # REST client wrapper
│   │   ├── websocket.go          # WebSocket wrapper
│   │   ├── orders.go             # Order management
│   │   └── models.go             # Binance models
│   │
│   ├── telegram/                 # Telegram integration
│   │   ├── bot.go                # Bot setup
│   │   ├── handlers.go           # Command handlers
│   │   └── notifications.go      # Notification sending
│   │
│   ├── models/                   # Domain models
│   │   ├── kline.go
│   │   ├── trade.go
│   │   ├── signal.go
│   │   ├── position.go
│   │   └── config.go
│   │
│   └── pkg/                      # Shared utilities
│       ├── logger/
│       │   └── logger.go         # Zap logger setup
│       ├── config/
│       │   └── config.go         # Viper config
│       └── utils/
│           ├── time.go
│           └── math.go
│
├── migrations/                   # SQL migrations
│   ├── 001_initial.up.sql
│   └── 001_initial.down.sql
│
├── docker/
│   ├── Dockerfile
│   ├── Dockerfile.dev
│   └── docker-compose.yml
│
├── scripts/
│   ├── build.sh
│   └── migrate.sh
│
├── configs/
│   ├── config.yaml
│   └── config.example.yaml
│
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

### Go Module Dependencies (go.mod)

```go
module github.com/yourusername/zec-trader

go 1.22

require (
    // Binance Official SDK
    github.com/binance/binance-connector-go v0.6.0
    
    // HTTP Framework (choose one)
    github.com/gin-gonic/gin v1.9.1
    // OR github.com/gofiber/fiber/v2 v2.52.0
    
    // WebSocket
    github.com/gorilla/websocket v1.5.1
    
    // Database
    github.com/jackc/pgx/v5 v5.5.0
    github.com/redis/go-redis/v9 v9.3.0
    
    // Technical Analysis (Pure Go, no CGO)
    github.com/cinar/indicator v1.3.0
    
    // CLI
    github.com/spf13/cobra v1.8.0
    github.com/spf13/viper v1.18.0
    
    // Utilities
    github.com/shopspring/decimal v1.3.1
    go.uber.org/zap v1.26.0
    gopkg.in/telebot.v3 v3.2.1
    
    // Testing
    github.com/stretchr/testify v1.8.4
)
```

---

## Frontend: Vue 3

### Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          FRONTEND STACK (Vue 3)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CORE                              │  VERSION    │  PURPOSE                 │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Vue                               │  3.4+       │  UI Framework            │
│  Vite                              │  5.0+       │  Build tool              │
│  TypeScript                        │  5.3+       │  Type safety             │
│  Vue Router                        │  4.2+       │  Routing                 │
│  Pinia                             │  2.1+       │  State management        │
│                                                                             │
│  STYLING                           │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Tailwind CSS                      │  3.4+       │  Utility-first CSS       │
│  Headless UI                       │  1.7+       │  Accessible components   │
│  Heroicons                         │  2.0+       │  Icons                   │
│                                                                             │
│  CHARTS & VISUALIZATION            │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Lightweight Charts (TradingView)  │  4.1+       │  Candlestick charts      │
│  Chart.js                          │  4.4+       │  Performance charts      │
│  vue-chartjs                       │  5.2+       │  Vue wrapper             │
│                                                                             │
│  REAL-TIME                         │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Socket.io-client                  │  4.7+       │  WebSocket client        │
│  VueUse                            │  10.7+      │  Composition utilities   │
│                                                                             │
│  FORMS & VALIDATION                │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  VeeValidate                       │  4.12+      │  Form validation         │
│  Zod                               │  3.22+      │  Schema validation       │
│                                                                             │
│  HTTP & API                        │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  Axios                             │  1.6+       │  HTTP client             │
│  TanStack Query (Vue Query)        │  5.0+       │  Server state management │
│                                                                             │
│  DEVELOPMENT                       │             │                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│  ESLint                            │  8.55+      │  Linting                 │
│  Prettier                          │  3.1+       │  Formatting              │
│  Vitest                            │  1.1+       │  Unit testing            │
│  Playwright                        │  1.40+      │  E2E testing             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Project Structure

```
web-ui/
├── src/
│   ├── main.ts                   # App entry point
│   ├── App.vue                   # Root component
│   │
│   ├── assets/                   # Static assets
│   │   └── styles/
│   │       └── main.css          # Tailwind imports
│   │
│   ├── components/               # Reusable components
│   │   ├── common/
│   │   │   ├── Button.vue
│   │   │   ├── Card.vue
│   │   │   ├── Modal.vue
│   │   │   └── Input.vue
│   │   ├── charts/
│   │   │   ├── CandlestickChart.vue
│   │   │   ├── EquityCurve.vue
│   │   │   └── IndicatorChart.vue
│   │   ├── trading/
│   │   │   ├── PositionCard.vue
│   │   │   ├── SignalAlert.vue
│   │   │   ├── TradeHistory.vue
│   │   │   └── OrderForm.vue
│   │   └── dashboard/
│   │       ├── StatsCard.vue
│   │       ├── PerformanceGrid.vue
│   │       └── ActivityFeed.vue
│   │
│   ├── views/                    # Page components
│   │   ├── Dashboard.vue
│   │   ├── Trading.vue
│   │   ├── Backtest.vue
│   │   ├── Settings.vue
│   │   └── History.vue
│   │
│   ├── stores/                   # Pinia stores
│   │   ├── trading.ts            # Trading state
│   │   ├── market.ts             # Market data
│   │   ├── config.ts             # User config
│   │   └── auth.ts               # Authentication
│   │
│   ├── composables/              # Vue composables
│   │   ├── useWebSocket.ts       # WebSocket connection
│   │   ├── useTrading.ts         # Trading operations
│   │   └── useNotifications.ts   # Toast notifications
│   │
│   ├── services/                 # API services
│   │   ├── api.ts                # Axios instance
│   │   ├── tradingService.ts
│   │   ├── marketService.ts
│   │   └── configService.ts
│   │
│   ├── types/                    # TypeScript types
│   │   ├── trading.ts
│   │   ├── market.ts
│   │   └── api.ts
│   │
│   └── router/                   # Vue Router
│       └── index.ts
│
├── public/
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

---

## Database: PostgreSQL + TimescaleDB

### Why PostgreSQL + TimescaleDB?

| Database | Pros | Cons | Best For |
|----------|------|------|----------|
| **PostgreSQL + TimescaleDB** | Time-series optimized, ACID, mature, great tooling | More setup than SQLite | ⭐ **Our choice** |
| ClickHouse | Excellent analytics, blazing fast | Overkill for single asset, complex ops | Large-scale analytics |
| DuckDB | Great for analytics, embedded | Limited real-time writes | Backtesting only |
| SQLite | Simple, no server | Poor concurrent writes | Prototyping |

**Recommendation: PostgreSQL + TimescaleDB**

- TimescaleDB hypertables are perfect for kline data (time-series)
- Automatic partitioning and compression
- Full SQL support for complex queries
- Excellent for both OLTP (trades) and OLAP (analytics)
- Great tooling and community

### Schema Design

```sql
-- Enable TimescaleDB extension
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- ═══════════════════════════════════════════════════════════════════════════
-- KLINES (Candlestick Data) - TimescaleDB Hypertable
-- ═══════════════════════════════════════════════════════════════════════════

CREATE TABLE klines (
    time          TIMESTAMPTZ      NOT NULL,
    symbol        VARCHAR(20)      NOT NULL,
    interval      VARCHAR(10)      NOT NULL,  -- '5m', '15m', '30m', '1h'
    open          DECIMAL(20, 8)   NOT NULL,
    high          DECIMAL(20, 8)   NOT NULL,
    low           DECIMAL(20, 8)   NOT NULL,
    close         DECIMAL(20, 8)   NOT NULL,
    volume        DECIMAL(30, 8)   NOT NULL,
    quote_volume  DECIMAL(30, 8)   NOT NULL,
    trades_count  INTEGER          NOT NULL,
    
    PRIMARY KEY (symbol, interval, time)
);

-- Convert to hypertable (auto-partitioning by time)
SELECT create_hypertable('klines', 'time', 
    chunk_time_interval => INTERVAL '1 day'
);

-- Compression policy (compress chunks older than 7 days)
ALTER TABLE klines SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'symbol, interval'
);
SELECT add_compression_policy('klines', INTERVAL '7 days');

-- Retention policy (optional: delete data older than 1 year)
-- SELECT add_retention_policy('klines', INTERVAL '1 year');


-- ═══════════════════════════════════════════════════════════════════════════
-- TRADES (Executed Trades)
-- ═══════════════════════════════════════════════════════════════════════════

CREATE TABLE trades (
    id              UUID             PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at      TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    
    -- Trade identification
    symbol          VARCHAR(20)      NOT NULL,
    mode            VARCHAR(20)      NOT NULL,  -- 'live', 'simulation', 'backtest'
    session_id      UUID,                       -- Links to trading session
    
    -- Entry details
    entry_time      TIMESTAMPTZ      NOT NULL,
    entry_price     DECIMAL(20, 8)   NOT NULL,
    entry_type      VARCHAR(20)      NOT NULL,  -- 'market', 'limit'
    entry_order_id  VARCHAR(100),               -- Binance order ID
    
    -- Position
    side            VARCHAR(10)      NOT NULL,  -- 'long', 'short'
    quantity        DECIMAL(20, 8)   NOT NULL,
    quantity_usd    DECIMAL(20, 8)   NOT NULL,
    
    -- Exit details (null while open)
    exit_time       TIMESTAMPTZ,
    exit_price      DECIMAL(20, 8),
    exit_type       VARCHAR(20),                -- 'target', 'stop_loss', 'manual', 'signal'
    exit_order_id   VARCHAR(100),
    
    -- Targets
    target_price    DECIMAL(20, 8)   NOT NULL,
    stop_loss_price DECIMAL(20, 8)   NOT NULL,
    
    -- P&L (calculated on close)
    gross_pnl       DECIMAL(20, 8),
    fees            DECIMAL(20, 8),
    net_pnl         DECIMAL(20, 8),
    pnl_percent     DECIMAL(10, 4),
    
    -- Metadata
    scenario        VARCHAR(50),                -- 'range_bound', 'momentum', 'breakout'
    confluence_score DECIMAL(5, 2),
    signal_data     JSONB,                      -- Full signal details
    
    -- Status
    status          VARCHAR(20)      NOT NULL DEFAULT 'open'  -- 'open', 'closed', 'cancelled'
);

CREATE INDEX idx_trades_session ON trades(session_id);
CREATE INDEX idx_trades_status ON trades(status);
CREATE INDEX idx_trades_entry_time ON trades(entry_time DESC);


-- ═══════════════════════════════════════════════════════════════════════════
-- SIGNALS (Generated Trading Signals)
-- ═══════════════════════════════════════════════════════════════════════════

CREATE TABLE signals (
    id              UUID             PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at      TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    
    symbol          VARCHAR(20)      NOT NULL,
    signal_type     VARCHAR(10)      NOT NULL,  -- 'buy', 'sell'
    scenario        VARCHAR(50)      NOT NULL,
    price           DECIMAL(20, 8)   NOT NULL,
    
    -- Analysis
    confluence_score DECIMAL(5, 2)   NOT NULL,
    indicators      JSONB            NOT NULL,  -- All indicator values
    
    -- Targets
    target_price    DECIMAL(20, 8)   NOT NULL,
    stop_loss_price DECIMAL(20, 8)   NOT NULL,
    
    -- Outcome
    status          VARCHAR(20)      NOT NULL DEFAULT 'pending',  
                                     -- 'pending', 'executed', 'skipped', 'expired'
    executed_at     TIMESTAMPTZ,
    trade_id        UUID             REFERENCES trades(id),
    skip_reason     VARCHAR(200)
);

CREATE INDEX idx_signals_created ON signals(created_at DESC);
CREATE INDEX idx_signals_status ON signals(status);


-- ═══════════════════════════════════════════════════════════════════════════
-- SESSIONS (Trading Sessions)
-- ═══════════════════════════════════════════════════════════════════════════

CREATE TABLE sessions (
    id              UUID             PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at      TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    ended_at        TIMESTAMPTZ,
    
    mode            VARCHAR(20)      NOT NULL,  -- 'live', 'simulation', 'backtest'
    execution_mode  VARCHAR(20)      NOT NULL,  -- 'auto', 'semi-auto', 'signal'
    
    -- Configuration snapshot
    initial_capital DECIMAL(20, 8)   NOT NULL,
    config          JSONB            NOT NULL,
    
    -- Results (updated during session)
    final_capital   DECIMAL(20, 8),
    total_trades    INTEGER          DEFAULT 0,
    winning_trades  INTEGER          DEFAULT 0,
    losing_trades   INTEGER          DEFAULT 0,
    gross_pnl       DECIMAL(20, 8)   DEFAULT 0,
    total_fees      DECIMAL(20, 8)   DEFAULT 0,
    net_pnl         DECIMAL(20, 8)   DEFAULT 0,
    max_drawdown    DECIMAL(10, 4),
    
    -- Status
    status          VARCHAR(20)      NOT NULL DEFAULT 'running'  
                                     -- 'running', 'paused', 'stopped', 'completed'
);


-- ═══════════════════════════════════════════════════════════════════════════
-- CONFIGURATION (User Settings)
-- ═══════════════════════════════════════════════════════════════════════════

CREATE TABLE config (
    key             VARCHAR(100)     PRIMARY KEY,
    value           JSONB            NOT NULL,
    updated_at      TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    description     TEXT
);

-- Insert default configuration
INSERT INTO config (key, value, description) VALUES
('risk', '{
    "max_risk_per_trade": 2.0,
    "daily_loss_limit": 5.0,
    "max_consecutive_losses": 3,
    "max_open_positions": 1,
    "position_size_mode": "risk_based",
    "position_size_pct": 100
}'::jsonb, 'Risk management settings'),

('execution', '{
    "slippage_tolerance": 0.1,
    "breakout_slippage": 0.3,
    "max_slippage": 0.5,
    "limit_timeout_seconds": 30,
    "partial_fill_threshold": 80,
    "min_liquidity_usd": 10000,
    "max_spread_pct": 0.15
}'::jsonb, 'Order execution settings'),

('indicators', '{
    "rsi_period": 14,
    "rsi_overbought": 70,
    "rsi_oversold": 30,
    "ema_fast": 8,
    "ema_medium": 21,
    "ema_slow": 55,
    "bb_period": 20,
    "bb_std": 2,
    "atr_period": 14,
    "confluence_threshold": 70
}'::jsonb, 'Technical indicator settings'),

('notifications', '{
    "telegram_enabled": true,
    "telegram_chat_id": null,
    "notify_signals": true,
    "notify_trades": true,
    "notify_daily_summary": true,
    "quiet_hours_enabled": false,
    "quiet_hours_start": "23:00",
    "quiet_hours_end": "07:00"
}'::jsonb, 'Notification settings');


-- ═══════════════════════════════════════════════════════════════════════════
-- USEFUL VIEWS
-- ═══════════════════════════════════════════════════════════════════════════

-- Daily performance summary
CREATE VIEW daily_performance AS
SELECT 
    DATE(entry_time AT TIME ZONE 'America/Sao_Paulo') as trade_date,
    mode,
    COUNT(*) as total_trades,
    SUM(CASE WHEN net_pnl > 0 THEN 1 ELSE 0 END) as winning_trades,
    SUM(CASE WHEN net_pnl <= 0 THEN 1 ELSE 0 END) as losing_trades,
    ROUND(SUM(CASE WHEN net_pnl > 0 THEN 1 ELSE 0 END)::DECIMAL / COUNT(*) * 100, 2) as win_rate,
    SUM(gross_pnl) as gross_pnl,
    SUM(fees) as total_fees,
    SUM(net_pnl) as net_pnl
FROM trades
WHERE status = 'closed'
GROUP BY DATE(entry_time AT TIME ZONE 'America/Sao_Paulo'), mode
ORDER BY trade_date DESC;

-- Latest klines per interval
CREATE VIEW latest_klines AS
SELECT DISTINCT ON (symbol, interval)
    *
FROM klines
ORDER BY symbol, interval, time DESC;
```

---

## Redis

### Purpose

| Use Case | Implementation |
|----------|----------------|
| **Caching** | Latest klines, indicator values, order book |
| **Real-time State** | Current price, position status, session state |
| **Pub/Sub** | Signal broadcasting, price updates to WebSocket clients |
| **Rate Limiting** | API rate limit tracking |
| **Distributed Locks** | Prevent duplicate order execution |

### Key Structure

```
# Real-time market data
market:zecusdt:price                    # Current price (string)
market:zecusdt:kline:5m                 # Latest 5m kline (hash)
market:zecusdt:kline:15m                # Latest 15m kline (hash)
market:zecusdt:orderbook                # Order book snapshot (JSON)

# Indicator cache (expires after interval)
indicators:zecusdt:5m:rsi               # RSI value (string, TTL 5m)
indicators:zecusdt:5m:macd              # MACD values (hash, TTL 5m)
indicators:zecusdt:5m:confluence        # Confluence score (string, TTL 5m)

# Trading state
trading:session:current                 # Current session ID
trading:position:zecusdt                # Current position (hash)
trading:stats:today                     # Today's stats (hash)

# Pub/Sub channels
channel:signals                         # New signal notifications
channel:trades                          # Trade execution notifications
channel:prices                          # Real-time price updates

# Rate limiting
ratelimit:binance:requests              # Request counter
ratelimit:binance:orders                # Order counter

# Locks
lock:order:zecusdt                      # Prevent duplicate orders
```

---

## Infrastructure

### Docker Compose (Development)

```yaml
version: '3.8'

services:
  # ═══════════════════════════════════════════════════════════════════════════
  # Backend API (Go)
  # ═══════════════════════════════════════════════════════════════════════════
  api:
    build:
      context: .
      dockerfile: docker/Dockerfile
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgres://trader:trader@postgres:5432/zec_trader?sslmode=disable
      - REDIS_URL=redis://redis:6379/0
      - BINANCE_API_KEY=${BINANCE_API_KEY}
      - BINANCE_API_SECRET=${BINANCE_API_SECRET}
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
    depends_on:
      - postgres
      - redis
    volumes:
      - ./configs:/app/configs
    command: ./api

  # ═══════════════════════════════════════════════════════════════════════════
  # Data Collector (Go - Background Worker)
  # ═══════════════════════════════════════════════════════════════════════════
  collector:
    build:
      context: .
      dockerfile: docker/Dockerfile
    environment:
      - DATABASE_URL=postgres://trader:trader@postgres:5432/zec_trader?sslmode=disable
      - REDIS_URL=redis://redis:6379/0
      - BINANCE_API_KEY=${BINANCE_API_KEY}
      - BINANCE_API_SECRET=${BINANCE_API_SECRET}
    depends_on:
      - postgres
      - redis
    command: ./collector

  # ═══════════════════════════════════════════════════════════════════════════
  # Trading Engine (Go - Background Worker)
  # ═══════════════════════════════════════════════════════════════════════════
  trader:
    build:
      context: .
      dockerfile: docker/Dockerfile
    environment:
      - DATABASE_URL=postgres://trader:trader@postgres:5432/zec_trader?sslmode=disable
      - REDIS_URL=redis://redis:6379/0
      - BINANCE_API_KEY=${BINANCE_API_KEY}
      - BINANCE_API_SECRET=${BINANCE_API_SECRET}
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
      - TELEGRAM_CHAT_ID=${TELEGRAM_CHAT_ID}
    depends_on:
      - postgres
      - redis
      - collector
    command: ./trader

  # ═══════════════════════════════════════════════════════════════════════════
  # Frontend (Vue 3)
  # ═══════════════════════════════════════════════════════════════════════════
  web:
    build:
      context: ./web-ui
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    volumes:
      - ./web-ui:/app
      - /app/node_modules
    command: npm run dev -- --host

  # ═══════════════════════════════════════════════════════════════════════════
  # PostgreSQL + TimescaleDB
  # ═══════════════════════════════════════════════════════════════════════════
  postgres:
    image: timescale/timescaledb:latest-pg15
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=trader
      - POSTGRES_PASSWORD=trader
      - POSTGRES_DB=zec_trader
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./migrations/init.sql:/docker-entrypoint-initdb.d/init.sql

  # ═══════════════════════════════════════════════════════════════════════════
  # Redis
  # ═══════════════════════════════════════════════════════════════════════════
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

  # ═══════════════════════════════════════════════════════════════════════════
  # Adminer (Database UI - Development Only)
  # ═══════════════════════════════════════════════════════════════════════════
  adminer:
    image: adminer
    ports:
      - "8080:8080"
    depends_on:
      - postgres

volumes:
  postgres_data:
  redis_data:
```

### Dockerfile (Go Multi-stage Build)

```dockerfile
# Build stage
FROM golang:1.22-alpine AS builder

WORKDIR /app

# Install dependencies
RUN apk add --no-cache git

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build binaries
RUN CGO_ENABLED=0 GOOS=linux go build -o api ./cmd/api
RUN CGO_ENABLED=0 GOOS=linux go build -o trader ./cmd/trader
RUN CGO_ENABLED=0 GOOS=linux go build -o collector ./cmd/collector
RUN CGO_ENABLED=0 GOOS=linux go build -o cli ./cmd/cli

# Runtime stage
FROM alpine:3.19

WORKDIR /app

# Install CA certificates for HTTPS
RUN apk --no-cache add ca-certificates tzdata

# Copy binaries from builder
COPY --from=builder /app/api .
COPY --from=builder /app/trader .
COPY --from=builder /app/collector .
COPY --from=builder /app/cli .

# Default command
CMD ["./api"]
```

### Makefile

```makefile
.PHONY: build run test lint clean docker-up docker-down migrate

# Build all binaries
build:
	go build -o bin/api ./cmd/api
	go build -o bin/trader ./cmd/trader
	go build -o bin/collector ./cmd/collector
	go build -o bin/cli ./cmd/cli

# Run API server
run-api:
	go run ./cmd/api

# Run trader
run-trader:
	go run ./cmd/trader

# Run collector
run-collector:
	go run ./cmd/collector

# Run tests
test:
	go test -v -race -cover ./...

# Run tests with coverage report
test-coverage:
	go test -v -race -coverprofile=coverage.out ./...
	go tool cover -html=coverage.out -o coverage.html

# Lint code
lint:
	golangci-lint run

# Clean build artifacts
clean:
	rm -rf bin/
	rm -f coverage.out coverage.html

# Docker commands
docker-up:
	docker-compose -f docker/docker-compose.yml up -d

docker-down:
	docker-compose -f docker/docker-compose.yml down

docker-logs:
	docker-compose -f docker/docker-compose.yml logs -f

# Database migrations
migrate-up:
	migrate -path migrations -database "$(DATABASE_URL)" up

migrate-down:
	migrate -path migrations -database "$(DATABASE_URL)" down 1

migrate-create:
	migrate create -ext sql -dir migrations -seq $(name)

# Generate mocks
mocks:
	mockgen -source=internal/core/engine/trading.go -destination=internal/core/engine/mocks/trading_mock.go

# CLI shortcuts
cli:
	go run ./cmd/cli $(ARGS)

backtest:
	go run ./cmd/cli backtest $(ARGS)

simulate:
	go run ./cmd/cli simulate $(ARGS)
```

### Production Considerations

For production deployment, consider:

| Component | Development | Production |
|-----------|-------------|------------|
| **Deployment** | Docker Compose | Single binary + systemd OR K8s |
| **Database** | Single instance | Managed PostgreSQL (AWS RDS, GCP Cloud SQL) |
| **Redis** | Single instance | Redis Cluster or Managed (ElastiCache) |
| **API** | Single instance | Multiple replicas behind load balancer |
| **SSL/TLS** | Self-signed | Let's Encrypt / Cloudflare |
| **Secrets** | .env file | Kubernetes Secrets / Vault / AWS SSM |
| **Monitoring** | Docker logs | Prometheus + Grafana |
| **Logging** | Console (zap) | ELK Stack / CloudWatch / Loki |

### Go Deployment Advantage

With Go, you can deploy as a **single binary** without containers:

```bash
# Build for Linux
GOOS=linux GOARCH=amd64 go build -o zec-trader ./cmd/api

# Copy to server
scp zec-trader user@server:/opt/zec-trader/

# Create systemd service
sudo cat > /etc/systemd/system/zec-trader.service << EOF
[Unit]
Description=ZEC Trading Bot
After=network.target

[Service]
Type=simple
User=trader
WorkingDirectory=/opt/zec-trader
ExecStart=/opt/zec-trader/zec-trader
Restart=always
RestartSec=5
Environment=DATABASE_URL=postgres://...
Environment=REDIS_URL=redis://...

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl enable zec-trader
sudo systemctl start zec-trader
```

---

## Summary

| Layer | Technology | Reason |
|-------|------------|--------|
| **Backend** | Go 1.22 + Gin/Fiber | Native concurrency, single binary deployment, type safety |
| **Binance SDK** | binance-connector-go | Official SDK, full API coverage |
| **Indicators** | github.com/cinar/indicator | Pure Go, no CGO dependency |
| **Frontend** | Vue 3 + Vite + Tailwind | Modern, fast, great DX |
| **Database** | PostgreSQL + TimescaleDB | Perfect for time-series + OLTP |
| **Cache** | Redis | Real-time state, pub/sub, caching |
| **Charts** | TradingView Lightweight Charts | Professional candlestick charts |
| **Container** | Docker + Docker Compose | Easy local development |
| **CLI** | Cobra | Industry standard for Go CLIs |
| **Logging** | Zap | High-performance structured logging |

---

## Version Requirements

```
# Minimum versions
Go:          >= 1.22
Node.js:     >= 18.0
PostgreSQL:  >= 15.0
TimescaleDB: >= 2.11
Redis:       >= 7.0
Docker:      >= 24.0
```
