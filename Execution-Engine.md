# Execution Engine

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`ExecutionEngine` is the stateful core. It gates, sizes, caps, and records trade signals, and keeps an in-memory paper position book.

## Quick Example

```julia
using DendriteTrader

engine = ExecutionEngine(
    confidence_threshold   = Float32(0.85),
    max_position_size      = 10.0,
    max_portfolio_exposure = 100_000.0,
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
```

## ExecutionEngine

```julia
ExecutionEngine(; confidence_threshold=0.85f0, max_position_size=10.0,
                max_portfolio_exposure=Inf, payoff_ratio=1.5,
                log_file=nothing, truncate=false)
```

The constructor throws `ArgumentError` unless `max_portfolio_exposure > 0` (`Inf` means unlimited). If `log_file` is set, its parent directory is created and the file is opened for append (or truncated when `truncate=true`). A finalizer calls `close_log!`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `confidence_threshold` | `Float32` | 0.85 | Minimum confidence to execute |
| `max_position_size` | `Float64` | 10.0 | Hard cap on units per signal |
| `max_portfolio_exposure` | `Float64` | `Inf` | Cap on total gross notional exposure across tickers |
| `payoff_ratio` | `Float64` | 1.5 | Odds-style average win/loss ratio for Kelly sizing |
| `positions` | `Dict{String, Float64}` | empty | Signed open quantity per ticker |
| `last_prices` | `Dict{String, Float64}` | empty | Last execution price per ticker (used for exposure) |
| `total_signals` / `executed_signals` / `rejected_signals` | `Int` | 0 | Counters behind `fill_rate` |
| `should_stop` | `Threads.Atomic{Bool}` | `false` | Stop flag for the ZMQ listener |
| `events` | `Vector{SignalEvent}` | empty | In-memory event history |
| `log_file` | `Union{String, Nothing}` | `nothing` | Optional JSON-lines event log path |
| `log_io` | `Union{IOStream, Nothing}` | `nothing` | Open handle for the event log |
| `log_lock` | `ReentrantLock` | — | Serializes `log_io` writes |

## load_config

```julia
load_config(path) -> ExecutionEngine
```

Builds an engine from a flat TOML (`.toml`) or YAML (`.yaml` / `.yml`) file. Omitted keys keep the constructor defaults.

| Key | Accepted value |
|-----|----------------|
| `confidence_threshold` | Finite number in `[0, 1]` (converted to `Float32`) |
| `max_position_size` | Positive finite number |
| `max_portfolio_exposure` | Positive finite number (omit it for the `Inf` default) |
| `payoff_ratio` | Positive finite number |
| `log_file` | String, or YAML `null`. A relative path is resolved against the config file's directory |
| `truncate` | Boolean |

`ArgumentError` is raised for an unsupported extension, a non-mapping root, a non-string key, an unknown key, a wrong-type value (booleans are not accepted as numbers), or a value out of range. TOML/YAML parser syntax errors propagate unchanged.

```toml
# engine.toml
confidence_threshold = 0.90
max_position_size = 25.0
max_portfolio_exposure = 100_000.0
payoff_ratio = 1.75
log_file = "events.jsonl"
truncate = true
```

```julia
engine = load_config("engine.toml")
```

## TradeSignal

```julia
struct TradeSignal
    ticker::String        # venue symbol
    side::TradeSide       # Buy / Sell / Neutral
    price::Float64        # expected execution price
    quantity::Float64     # producer-provided units (the engine sizes its own)
    confidence::Float32   # model output in [0.0, 1.0]
    timestamp_ns::Int64   # Unix nanoseconds at signal creation
end
```

`TradeSignal(d::AbstractDict)` does not validate. Missing keys fall back to `"UNKNOWN"`, `0.0`, or `0`, and any side other than `"BUY"`/`"SELL"` becomes `Neutral`. Call `validate_signal` first (the ZMQ listener does).

### TradeSide

```julia
@enum TradeSide Buy=1 Sell=2 Neutral=0
```

### Signal Format (JSON)

```json
{
  "ticker":       "MARKET-PAIR",
  "side":         "BUY",
  "price":        100.0,
  "quantity":     1.0,
  "confidence":   0.92,
  "timestamp_ns": 1744156800000000000
}
```

### validate_signal

```julia
validate_signal(d::AbstractDict) -> Union{Nothing, String}
```

Returns `nothing` when valid, otherwise an error message. Checks, in order:

- required fields present: `ticker`, `side`, `price`, `confidence`, `timestamp_ns` (`quantity` is not required)
- `ticker` is a non-empty string
- `side` is `"BUY"`, `"SELL"`, or `"NEUTRAL"`
- `price` is a real number (not `Bool`), finite, and `> 0`
- `confidence` is a real number (not `Bool`), finite, and in `[0.0, 1.0]`
- `timestamp_ns` is an integer (not `Bool`) and `> 0`

## execute_signal!

```julia
execute_signal!(engine, signal, account_balance=10_000.0;
                observed_ns=nothing, position_units_override=nothing) -> ExecutionDecision
```

Steps (see the flowchart in [Architecture](Architecture.md)):

1. Increment `total_signals` and compute latency (`observed_ns` makes it deterministic for replay).
2. Confidence gate (`passes_gate`). Failure → `gate_reject`.
3. `Neutral` side → `neutral_reject`.
4. `size_position(confidence, price, account_balance, payoff_ratio)`.
5. Units = `min(position.units, max_position_size)`, or `position_units_override` if given. The override must be finite, non-negative, and `<= max_position_size`, else `ArgumentError`.
6. Units `<= 0` → `zero_reject`.
7. `applied_fraction = units × price / account_balance` (0 when balance `<= 0`).
8. Portfolio cap: projected exposure = `portfolio_risk(engine)` − this ticker's current exposure + `|projected quantity| × signal.price`. If it exceeds `max_portfolio_exposure` → `portfolio_reject`. A signal that lowers the exposure, such as one that only reduces an existing position, passes.
9. Update `positions` (Buy adds, Sell subtracts) and set `last_prices[ticker] = signal.price`.
10. Record an `executed` event and return the decision.

### Portfolio exposure

```julia
portfolio_risk(engine) -> Float64
```

`Σ |positions[t]| × last_prices[t]` over all tickers. Positions are marked at their last execution price in this engine, not at a live market price.

## ExecutionDecision

| Field | Type | Description |
|-------|------|-------------|
| `signal` | `TradeSignal` | Original signal |
| `executed` | `Bool` | Whether the signal was executed |
| `reason` | `String` | `"executed"` or the rejection reason |
| `kelly_fraction` | `Float64` | Kelly fraction from `size_position` (0 for gate/neutral rejects) |
| `applied_fraction` | `Float64` | `units × price / account_balance` after capping (0 when rejected) |
| `position_units` | `Float64` | Units traded (0 when rejected) |
| `latency_ns` | `Int64` | Latency from `signal.timestamp_ns` to observation |

## SignalEvent

| Field | Type | Description |
|-------|------|-------------|
| `event_type` | `String` | `executed`, `gate_reject`, `neutral_reject`, `zero_reject`, `portfolio_reject` |
| `ticker` | `String` | Market symbol |
| `confidence` | `Float32` | Signal confidence |
| `side` | `String` | `string(signal.side)`, i.e. `"Buy"`, `"Sell"`, or `"Neutral"` |
| `reason` | `String` | Rejection reason (empty for `executed` and `neutral_reject`) |
| `kelly_fraction` | `Float64` | Kelly fraction (0 for gate and neutral rejects) |
| `latency_ns` | `Int64` | Latency in nanoseconds |
| `timestamp` | `Float64` | Wall-clock `time()` when the event was created |
| `executed` | `Bool` | Whether the signal was executed |
| `position_units` | `Float64` | Units traded |
| `applied_fraction` | `Float64` | Applied account fraction |

Constructors: a keyword convenience constructor, a backward-compatible 8-argument positional constructor (sets `executed=false`, `position_units=0.0`, `applied_fraction=0.0`), and `SignalEvent(d::AbstractDict)` for parsed JSON.

## Event Persistence

With `log_file` set, every recorded `SignalEvent` is written as one JSON line containing all fields plus `"schema_version": 1`. Writes are serialized by `log_lock`. `stop!` and the end of `start!` flush the log. `close_log!` flushes and closes it.

```julia
engine = ExecutionEngine(log_file = "events.jsonl", truncate = true)
# ... process signals ...
close_log!(engine)
history = load_history("events.jsonl")   # Vector{SignalEvent}
```

`load_history(path)` returns an empty vector for a missing file. It skips blank lines, and it skips (with a `@warn`) malformed lines and lines whose `schema_version` is not `1`. A line without `schema_version` is accepted.

## Helper Functions

| Function | Description |
|----------|-------------|
| `latency_ns(signal)` | `round(Int64, time() * 1e9) - signal.timestamp_ns`, floored at 0. Uses `time()` (Float64 seconds), so resolution is coarser than 1 ns |
| `latency_ns(signal, observed_ns)` | Same, with a caller-supplied observation time (used by the backtest) |
| `passes_gate(signal, threshold::Float32)` | `signal.confidence >= threshold` |
| `fill_rate(engine)` | `executed_signals / total_signals` (0 when no signals) |
| `events(engine)` | The in-memory `Vector{SignalEvent}` |
| `portfolio_risk(engine)` | Current gross notional exposure |
| `close_log!(engine)` | Flush and close the event log handle |
| `load_history(path)` | Read a JSON-lines event log |
