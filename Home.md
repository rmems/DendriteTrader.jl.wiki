# DendriteTrader.jl

Julia strategy, diagnostics, paper-trading, and control-plane tooling for neural trading systems.

DendriteTrader consumes neural trade signals, applies confidence gating, sizes positions with integrated Kelly/fractional-Kelly helpers, tracks paper positions, and exposes read-only market-data utilities. It is intentionally scoped as the Julia-side control-plane layer; deterministic low-latency execution loops belong in Rust services such as `corpus-ipc`.

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started.md) | Installation, first signal, first backtest |
| [Architecture](Architecture.md) | Module hierarchy, ecosystem boundary, ASCII diagram |
| [Kelly Sizing](Kelly-Sizing.md) | SizingModule API, RiskTier, PositionSize |
| [Execution Engine](Execution-Engine.md) | ExecutionEngine, TradeSignal, execute_signal!, events |
| [ZMQ Listener](ZMQ-Listener.md) | start!, stop!, topic filtering, reconnection |
| [dYdX Client](dYdX-Client.md) | DydxClient, DydxPrice, get_price, RateLimiter, PriceCache |
| [Backtest](Backtest.md) | BacktestConfig, run_backtest, metrics, I/O |
| [Testing](Testing.md) | Test structure, CI matrix, running tests locally |

## Features

- **ZMQ SUB socket** — consumes JSON trade signals from Rust or other signal producers
- **Nanosecond latency tracking** — Unix-epoch timestamps aligned with Rust `timestamp_nanos`
- **Confidence gate** — only accepts signals above a configurable threshold
- **Integrated Kelly sizing** — `kelly_fraction`, `half_kelly`, `from_confidence`, and `size_position`
- **Paper position tracking** — updates in-memory positions for strategy/control-plane decisions
- **dYdX v4 market data** — read-only REST client for orderbook and oracle price queries

## Quick Start

```julia
using DendriteTrader

# Create an execution engine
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
println(decision)
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `ZMQ`   | ZeroMQ SUB socket for signal ingestion |
| `HTTP`  | REST calls to dYdX v4 indexer |
| `JSON`  | Signal deserialization |

## License

Dual-licensed under MIT or Apache-2.0.
