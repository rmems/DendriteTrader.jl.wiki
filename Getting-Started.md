# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Installation

### From the local project

```julia
] instantiate
```

### From GitHub

```julia
] add https://github.com/rmems/DendriteTrader.jl
```

### Dependencies

| Package | Compat | Purpose |
|---------|--------|---------|
| `HTTP` | 1.0, 2.7 | REST calls to the dYdX v4 indexer |
| `JSON` | 0.21, 1.9 | Signal, event log, and replay JSONL parsing |
| `LinearAlgebra` | 1.10 | Ridge solve in `RidgeClassifier` |
| `Printf` | 1.10 | Backtest summary formatting |
| `TOML` | 1 | `load_config` for `.toml` files |
| `YAML` | 0.4 | `load_config` for `.yaml` / `.yml` files |
| `ZMQ` | 1.2 | ZeroMQ SUB socket for signal ingestion |

Requires Julia >= 1.10 (`[compat] julia = "1.10"`). CI runs Julia 1.13, and the devcontainer image is `julia:1.12`.

## Your First Signal

Create an `ExecutionEngine`, build a `TradeSignal`, and call `execute_signal!`:

```julia
using DendriteTrader

engine = ExecutionEngine(
    confidence_threshold = Float32(0.85),
    max_position_fraction = 1.0,   # default per-ticker cap: projected notional <= 1.0 × balance
    payoff_ratio         = 1.5,
)

signal = TradeSignal(Dict(
    "ticker"       => "BTC-USD",
    "side"         => "BUY",
    "price"        => 100.0,
    "quantity"     => 1.0,
    "confidence"   => 0.92,
    "timestamp_ns" => time_ns(),
))

decision = execute_signal!(engine, signal, 10_000.0)

if decision.executed
    println("Executed: $(decision.signal.ticker)")
    println("  Units:          $(round(decision.position_units, digits=4))")
    println("  Kelly fraction: $(round(decision.kelly_fraction, digits=4))")
    println("  Latency:        $(decision.latency_ns) ns")
else
    println("Rejected: $(decision.reason)")
end
```

## Configure the Engine From a File

`load_config` builds an `ExecutionEngine` from a flat TOML or YAML file. Unknown keys and wrong-type values raise `ArgumentError`.

```yaml
# engine.yaml
confidence_threshold: 0.90
max_position_fraction: 0.8
max_portfolio_exposure: 100000.0
payoff_ratio: 1.75
log_file: events.jsonl      # resolved relative to this file
truncate: true
```

```julia
engine = load_config("engine.yaml")
```

See [Execution Engine](Execution-Engine.md#load_config) for the full schema.

## Your First Backtest

Load historical signals and replay them through the engine:

```julia
using DendriteTrader

# Configure
config = BacktestConfig(
    initial_balance      = 10_000.0,
    confidence_threshold = 0.85,
    payoff_ratio         = 1.5,
)

# Load historical signals (JSON or CSV)
signals = load_signals_json("data/signals.json")
# or: signals = load_signals_csv("data/signals.csv")

# Run backtest
result = run_backtest(config, signals)

# Print summary
print_summary(result)

# Export results
export_equity_csv(result, "output/equity.csv")
export_trade_log_json(result, "output/trades.json")
```

## Persisting Signal History

Every `SignalEvent` can be appended to a JSON-lines log as it is recorded, so
signal history and decisions survive process restarts:

```julia
using DendriteTrader

engine = ExecutionEngine(
    confidence_threshold = Float32(0.85),
    log_file             = "events.jsonl",
)

# ... process signals ...

close_log!(engine)          # flush and close (stop! also flushes)

history = load_history("events.jsonl")   # replay: Vector{SignalEvent}
```

`load_history` returns an empty vector for missing or empty files and skips
malformed lines with a warning.

## Your First ZMQ Listener

Connect to a live signal stream:

```julia
using DendriteTrader

engine = ExecutionEngine(confidence_threshold = Float32(0.85))

start!(
    engine;
    zmq_endpoint = "tcp://localhost:5555",
    on_decision = decision -> begin
        if decision.executed
            println("Executed: $(decision.signal.ticker) x $(round(decision.position_units, digits=4))")
        else
            println("Rejected: $(decision.reason)")
        end
    end,
)
```

Call `stop!(engine)` from another task to gracefully shut down.

## Fetching Market Data

```julia
using DendriteTrader

client = DydxClient(base_url = "https://indexer.dydx.trade/v4")

price = get_price(client, "BTC-USD")
if price !== nothing
    println("Mid:    \$$(mid_price(price))")
    println("Spread: $(spread_bps(price)) bps")
end
```

## Replaying Market Events

```julia
using DendriteTrader

session   = load_session_jsonl("test/fixtures/book_session.jsonl")
book      = OrderBookState(session.venue, session.instrument)
snapshots = replay!(book, session)
features  = microstructure_features(snapshots)
```

See [Market Replay](Market-Replay.md) and [Research Pipeline](Research-Pipeline.md).

## Next Steps

- [Architecture](Architecture.md) — understand the module hierarchy
- [Kelly Sizing](Kelly-Sizing.md) — deep dive into position sizing
- [Backtest](Backtest.md) — full backtest harness reference
- [Research Pipeline](Research-Pipeline.md) — features, labels, splits, baselines, spike encoder
