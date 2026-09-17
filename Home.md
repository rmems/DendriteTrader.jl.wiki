# DendriteTrader.jl

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Julia strategy, diagnostics, paper-trading, and control-plane tooling for neural trading systems.**

DendriteTrader consumes neural trade signals from Spiking Neural Networks, applies confidence gating, sizes positions with integrated Kelly/fractional-Kelly helpers, tracks paper positions, and exposes read-only market-data utilities. It is intentionally scoped as the Julia-side control-plane layer; deterministic low-latency execution loops belong in Rust services such as `corpus-ipc`.

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started.md) | Installation, first signal, first backtest |
| [Architecture](Architecture.md) | Module hierarchy, ecosystem boundary, data flow |
| [Kelly Sizing](Kelly-Sizing.md) | SizingModule API, RiskTier, PositionSize |
| [Execution Engine](Execution-Engine.md) | ExecutionEngine, TradeSignal, execute_signal!, events |
| [ZMQ Listener](ZMQ-Listener.md) | start!, stop!, topic filtering, reconnection |
| [dYdX Client](dYdX-Client.md) | DydxClient, DydxPrice, get_price, RateLimiter, PriceCache |
| [Backtest](Backtest.md) | BacktestConfig, run_backtest, metrics, I/O |
| [Testing](Testing.md) | Test structure, CI matrix, running tests locally |

## Ecosystem Role

DendriteTrader occupies the **Brain / control-plane** layer of the neurotrading ecosystem:

| Layer | Responsibility | Entity |
|-------|---------------|--------|
| **Strategy / Control** | Signal gating, sizing, diagnostics, backtesting | DendriteTrader.jl |
| **Execution / Muscle** | HFT loops, IPC, venue connectivity | corpus-ipc (Rust) |
| **Accounting** | Persistent ledger, energy, realized PnL | metabolic-ledger (Rust) |
| **Venue** | Order execution and market data | dYdX v4 |

## Core Components

| Component | Purpose |
|-----------|---------|
| `TradeSignal` | Validated signal struct (ticker, side, price, quantity, confidence, timestamp) |
| `ExecutionEngine` | Stateful engine with confidence gate + position tracking |
| `SizingModule` | Kelly Criterion sizing (kelly_fraction, half_kelly, size_position) |
| `DydxClient` | Read-only dYdX v4 REST client with rate limiting + caching |
| ZMQ Listener | Async signal ingestion with topic filtering and reconnection |
| `Backtest` | Paper-trading harness with Sharpe/Sortino/Calmar metrics |
| Event log | JSON-lines persistence via `log_file`, replay with `load_history` |

## Quick Start

```julia
using DendriteTrader

# Create engine
engine = ExecutionEngine(
    confidence_threshold = Float32(0.85),
    max_position_size    = 10.0,
    payoff_ratio         = 1.5,
)

# Process a signal
signal = TradeSignal(Dict(
    "ticker"       => "BTC-USD",
    "side"         => "BUY",
    "price"        => 100.0,
    "quantity"     => 1.0,
    "confidence"   => 0.92,
    "timestamp_ns" => time_ns(),
))

decision = execute_signal!(engine, signal, 10_000.0)
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `ZMQ` | ZeroMQ SUB socket for signal ingestion |
| `HTTP` | REST calls to dYdX v4 indexer |
| `JSON` | Signal deserialization |

## License

Dual-licensed under MIT or Apache-2.0.
