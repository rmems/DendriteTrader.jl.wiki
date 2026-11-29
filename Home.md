# DendriteTrader.jl

![A branching dendrite motif beside a stack of orderly paper replay records and an abstract market waveform](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**Julia strategy, diagnostics, paper-trading, and control-plane tooling for neural trading systems.**

DendriteTrader consumes neural trade signals, applies a confidence gate, sizes positions with built-in Kelly/fractional-Kelly helpers, enforces per-signal and portfolio-level exposure caps, tracks paper positions, and offers read-only dYdX v4 market data. It also contains an event-driven market-microstructure research layer: deterministic integer-tick L2 replay, causal features and labels, walk-forward splits, baseline forecast models, a delta spike encoder, and a latency-aware paper simulator with `metabolic-ledger` parity fixtures (#106).

It is experimental software. The README says it is not a production HFT runtime, a profit claim, or financial advice. Low-latency execution loops belong in Rust services such as `corpus-ipc`.

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started.md) | Installation, first signal, config file, first backtest |
| [Architecture](Architecture.md) | Module hierarchy, signal-to-decision flow, research pipeline, repository boundary |
| [Execution Engine](Execution-Engine.md) | `ExecutionEngine`, `load_config`, `execute_signal!`, portfolio exposure cap, events |
| [Kelly Sizing](Kelly-Sizing.md) | `SizingModule` API, `RiskTier`, `PositionSize` |
| [ZMQ Listener](ZMQ-Listener.md) | `start!`, `stop!`, topic filtering, reconnection |
| [dYdX Client](dYdX-Client.md) | `DydxClient`, `DydxPrice`, `get_price`, `RateLimiter`, `PriceCache` |
| [Backtest](Backtest.md) | `BacktestConfig`, `run_backtest`, position model, metrics, I/O |
| [Market Replay](Market-Replay.md) | `BookDelta`, `TradePrint`, `OrderBookState`, `replay!`, `load_session_jsonl` |
| [Research Pipeline](Research-Pipeline.md) | Features, normalization, labels, splits, forecast baselines, spike encoder |
| [Paper Simulation](Paper-Simulation.md) | `simulate!`, latency and feed clocks, `L2QueueApproximation` fills, `PaperPortfolio`, parity fixtures |
| [Testing](Testing.md) | Test layout, CI workflows, running tests locally |

## Ecosystem Role

| Layer | Responsibility | Entity |
|-------|---------------|--------|
| **Strategy / Control** | Signal gating, sizing, paper decisions, backtesting, research | DendriteTrader.jl |
| **Execution / Muscle** | Low-latency loops, IPC, venue connectivity | corpus-ipc (Rust) |
| **Accounting** | Persistent ledger, energy, realized PnL | metabolic-ledger (Rust) |
| **Venue (read-only)** | Market data | dYdX v4 indexer |

## Core Components

| Component | Purpose |
|-----------|---------|
| `TradeSignal` / `validate_signal` | Signal struct (ticker, side, price, quantity, confidence, timestamp_ns) and dictionary validation |
| `ExecutionEngine` | Confidence gate, Kelly sizing, position cap, portfolio exposure cap, in-memory positions |
| `load_config` | Build an `ExecutionEngine` from a flat TOML or YAML file |
| Event log | `SignalEvent` JSON lines via `log_file`; read back with `load_history` |
| `SizingModule` | `kelly_fraction`, `half_kelly`, `from_confidence`, `risk_tier`, `size_position` |
| ZMQ listener | `start!` / `stop!` with topic filtering and reconnect |
| `DydxClient` | Read-only dYdX v4 REST client with optional `RateLimiter` and `PriceCache` |
| `Backtest` | Paper-trading harness with return, drawdown, win rate, Sharpe, Sortino, Calmar |
| `Market` | Integer-tick L2 events, order book state, transactional replay |
| `Features` / `Experiments` | Causal microstructure features, z-score normalization, event-horizon labels, embargoed splits |
| `Models` / `Spikes` | `StationaryModel`, `ImbalanceRule`, `RidgeClassifier`; `DeltaEncoder` → `SpikeFrame` |
| `Simulation` | `simulate!` paper simulator: `FixedLatency`, feed-delay models, `L2QueueApproximation`, `FeeSchedule`, `RiskLimits`, `PaperPortfolio`, `SimulationResult` with SHA-256 `result_hash` |

## Quick Start

```julia
using DendriteTrader

engine = ExecutionEngine(
    confidence_threshold   = Float32(0.85),
    max_position_fraction  = 1.0,         # default; orders over a cap are rejected, not shrunk
    max_portfolio_exposure = 100_000.0,   # default Inf (unlimited)
    payoff_ratio           = 1.5,
)

signal = TradeSignal(Dict(
    "ticker"       => "MARKET-PAIR",
    "side"         => "BUY",
    "price"        => 100.0,
    "quantity"     => 1.0,
    "confidence"   => 0.92,
    "timestamp_ns" => time_ns(),
))

decision = execute_signal!(engine, signal, 10_000.0)
portfolio_risk(engine)   # gross notional exposure across tickers
```

## Dependencies

From `Project.toml` (`julia = "1.10"` compat):

| Package | Compat | Purpose |
|---------|--------|---------|
| `HTTP` | 1.0, 2.7 | REST calls to the dYdX v4 indexer |
| `JSON` | 0.21, 1.9 | Signal, event log, and replay JSONL parsing |
| `LinearAlgebra` | 1.10 | Ridge solve in `RidgeClassifier` |
| `Printf` | 1.10 | Backtest summary formatting |
| `SHA` | 0.7, 1 | `SimulationResult.result_hash` |
| `TOML` | 1 | `load_config` for `.toml` |
| `YAML` | 0.4 | `load_config` for `.yaml` / `.yml` |
| `ZMQ` | 1.2 | ZeroMQ SUB socket for signal ingestion |

## License

Dual-licensed under MIT or Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE-2.0`).

---

## Latest documentation refresh

- [Incremental paper replay](Paper-Simulation#incremental-paper-replay)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/DendriteTrader.jl?branch=main)
- [Repository revision reviewed](https://github.com/rmems/DendriteTrader.jl/tree/5ba0138cef92963ccd895b496d68b2d30734afbc)

*Wiki updates by Codex (OpenAI).*
