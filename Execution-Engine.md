# Execution Engine

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

The `ExecutionEngine` is the core stateful component that gates, sizes, and processes trade signals.

## Quick Example

```julia
using DendriteTrader

engine = ExecutionEngine(
    confidence_threshold = Float32(0.85),
    max_position_size    = 10.0,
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
```

## ExecutionEngine

```julia
ExecutionEngine(; confidence_threshold=0.85f0, max_position_size=10.0, payoff_ratio=1.5,
                log_file=nothing, truncate=false)
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `confidence_threshold` | `Float32` | 0.85 | Minimum SNN confidence to execute |
| `max_position_size` | `Float64` | 10.0 | Hard cap on position units |
| `payoff_ratio` | `Float64` | 1.5 | Odds-style average win/loss ratio for Kelly |
| `positions` | `Dict{String, Float64}` | empty | Current open positions (ticker -> quantity) |
| `log_file` | `Union{String, Nothing}` | `nothing` | Optional path to a JSON-lines event log; every `SignalEvent` is appended as it is recorded |
| `log_io` | `Union{IOStream, Nothing}` | `nothing` | Open file handle for the event log (if configured) |
| `log_lock` | `ReentrantLock` | — | Lock serializing `log_io` writes |

Pass `truncate=true` to truncate an existing log on open instead of appending.

## TradeSignal

```julia
struct TradeSignal
    ticker::String        # configurable venue symbol
    side::TradeSide       # Buy / Sell / Neutral
    price::Float64        # expected execution price (USD)
    quantity::Float64     # units to trade
    confidence::Float32   # SNN output [0.0, 1.0]
    timestamp_ns::Int64   # Unix nanoseconds
end
```

### TradeSide

```julia
@enum TradeSide Buy=1 Sell=2 Neutral=0
```

### Signal Format (JSON)

```json
{
  "ticker":       "BTC-USD",
  "side":         "BUY",
  "price":        100.0,
  "quantity":     1.0,
  "confidence":   0.92,
  "timestamp_ns": 1744156800000000000
}
```

### validate_signal

```julia
validate_signal(d::Dict) -> Union{Nothing, String}
```

Validates a signal dictionary. Returns `nothing` if valid, or an error message string. Checks: required fields, ticker non-empty, side in {BUY, SELL, NEUTRAL}, price > 0, confidence in [0, 1], timestamp_ns >= 0.

## execute_signal!

```julia
execute_signal!(engine, signal, account_balance=10_000.0) -> ExecutionDecision
```

Process one signal through the engine:

1. Check confidence gate (`passes_gate`)
2. Reject neutral signals
3. Compute Kelly sizing via `size_position`
4. Cap units at `max_position_size`
5. Update position book (buy adds, sell reduces)
6. Record `SignalEvent`

## ExecutionDecision

Result of processing one signal.

| Field | Type | Description |
|-------|------|-------------|
| `signal` | `TradeSignal` | Original signal |
| `executed` | `Bool` | Whether the signal was executed |
| `reason` | `String` | Rejection reason or "executed" |
| `kelly_fraction` | `Float64` | Requested Kelly fraction |
| `applied_fraction` | `Float64` | Actual fraction of account used |
| `position_units` | `Float64` | Units traded |
| `latency_ns` | `Int64` | End-to-end latency in nanoseconds |

## SignalEvent

Structured event for signal lifecycle tracking.

| Field | Type | Description |
|-------|------|-------------|
| `event_type` | `String` | "executed", "gate_reject", "neutral_reject", "zero_reject" |
| `ticker` | `String` | Market symbol |
| `confidence` | `Float32` | Signal confidence |
| `side` | `String` | "BUY", "SELL", or "NEUTRAL" |
| `reason` | `String` | Rejection reason (empty if executed) |
| `kelly_fraction` | `Float64` | Kelly fraction used |
| `latency_ns` | `Int64` | Latency in nanoseconds |
| `timestamp` | `Float64` | Wall-clock time of event |
| `executed` | `Bool` | Whether the signal was executed |
| `position_units` | `Float64` | Units traded for this event |
| `applied_fraction` | `Float64` | Actual fraction of account used |

## Event Persistence

Passing `log_file` to `ExecutionEngine` appends every `SignalEvent` to a
JSON-lines log as it is recorded, so signal history and decisions survive
process restarts. Writes are serialized through the engine's `log_lock` and
flushed by `stop!(engine)`; a `finalizer` also closes the handle on garbage
collection.

Each line is a JSON object with all `SignalEvent` fields plus a
`schema_version` field (currently `1`):

```julia
engine = ExecutionEngine(
    confidence_threshold = Float32(0.85),
    log_file             = "events.jsonl",
    truncate             = true,   # truncate existing log instead of appending
)
```

Close the handle explicitly when finished:

```julia
close_log!(engine)
```

Replay the log for audit or backtest comparison:

```julia
history = load_history("events.jsonl")  # Vector{SignalEvent}
```

`load_history` returns an empty vector for missing or empty files, skips
malformed lines with a warning, and skips lines whose `schema_version` does
not match the writer's version.

## Helper Functions

### latency_ns

```julia
latency_ns(signal) -> Int64
```

End-to-end latency from signal creation to now (nanoseconds).

### passes_gate

```julia
passes_gate(signal, threshold) -> Bool
```

True if `signal.confidence >= threshold`.

### fill_rate

```julia
fill_rate(engine) -> Float64
```

Fraction of signals executed vs. rejected.

### events

```julia
events(engine) -> Vector{SignalEvent}
```

Return the event log for the engine.

### close_log!

```julia
close_log!(engine)
```

Flush and close the event log file handle, if one is open.

### load_history

```julia
load_history(path) -> Vector{SignalEvent}
```

Load a JSON-lines event history written by an `ExecutionEngine` with
`log_file`. Returns an empty vector for missing or empty files; skips
malformed lines and lines with an unexpected `schema_version` with a warning.
