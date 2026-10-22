# Backtest

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Paper-trading backtest harness. Replays historical signals through the `ExecutionEngine` and computes performance metrics.

## Quick Example

```julia
using DendriteTrader

# Configure
config = BacktestConfig(
    initial_balance      = 10_000.0,
    confidence_threshold = 0.85,
    payoff_ratio         = 1.5,
)

# Load historical signals
signals = load_signals_json("data/signals.json")
# or: signals = load_signals_csv("data/signals.csv")

# Run backtest
result = run_backtest(config, signals)

# Print summary table
print_summary(result)

# Export results
export_equity_csv(result, "output/equity.csv")
export_trade_log_json(result, "output/trades.json")

# Optionally persist the backtest event trail as JSON lines
config_log = BacktestConfig(
    initial_balance = 10_000.0,
    log_file        = "backtest_events.jsonl",
)
result = run_backtest(config_log, signals)
```

## BacktestConfig

```julia
BacktestConfig(; initial_balance, confidence_threshold, payoff_ratio,
               max_position_size, max_position_fraction, risk_free_rate,
               slippage_pct, commission_pct, log_file)
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `initial_balance` | `Float64` | 10,000 | Starting account balance |
| `confidence_threshold` | `Float32` | 0.85 | Minimum signal confidence to execute |
| `payoff_ratio` | `Float64` | 1.5 | Average win/loss ratio for Kelly sizing |
| `max_position_size` | `Float64` | `Inf` | Optional absolute cap on order units; an entry above it is rejected, not shrunk. `NaN` or `<= 0` throws |
| `max_position_fraction` | `Float64` | `1.0` | Relative cap on the projected per-ticker position over the cash balance passed to `execute_signal!`; closes are exempt. Must be finite and positive |
| `risk_free_rate` | `Float64` | 0.0 | Annualized risk-free rate for Sharpe/Sortino |
| `slippage_pct` | `Float64` | 0.0 | Slippage percentage per trade |
| `commission_pct` | `Float64` | 0.0 | Commission percentage per trade |
| `log_file` | `Union{String, Nothing}` | `nothing` | Optional JSON-lines event log path forwarded to `ExecutionEngine` |

## run_backtest

```julia
run_backtest(config, signals; log_file=config.log_file) -> BacktestResult
```

Replay `Vector{TradeSignal}` through the engine. Applies slippage and commission when configured.
The `log_file` keyword overrides `config.log_file` if provided; pass `nothing` to disable logging.

### Engine Setup

`run_backtest` builds a fresh `ExecutionEngine` from `confidence_threshold`, `max_position_size`, `max_position_fraction`, `payoff_ratio`, and `log_file`. It does not pass `max_portfolio_exposure`, so the engine runs with the unlimited (`Inf`) default. Each signal is executed with `observed_ns = signal.timestamp_ns`, so latency does not depend on the wall clock. The engine's event log is closed (`close_log!`) when the run ends.

### Position Model

From the `run_backtest` docstring and loop:

- **Open**: the first executed signal for a ticker opens a long (`BUY`) or short (`SELL`) position at the slipped execution price, with the engine's Kelly-sized units. Commission is charged on entry.
- **Same-side signal while open**: ignored. The engine is not called, no event is recorded, and the first entry is kept. Only the mark price is updated.
- **Close**: an opposite-side signal closes the whole position (all-or-nothing). It is sent to the engine with `position_units_override` set to the entry units, so the engine's position book and event use the same quantity. Partial covers and flips are not supported.
- **Mark-to-market**: open positions are marked to the latest signal price for their ticker, including signals that the engine rejects (the unslipped price).

### Slippage and Commission

`apply_slippage` is adverse: buys fill at `price × (1 + slippage_pct/100)`, sells at `price × (1 − slippage_pct/100)`. Commission is `units × execution_price × commission_pct/100`, charged on both entry and close. Closed-trade `pnl` is gross PnL minus both commissions.

## BacktestResult

| Field | Type | Description |
|-------|------|-------------|
| `config` | `BacktestConfig` | Configuration used |
| `initial_balance` | `Float64` | Starting balance |
| `final_balance` | `Float64` | Ending balance (MTM equity) |
| `total_return` | `Float64` | Total return percentage |
| `max_drawdown` | `Float64` | Maximum drawdown percentage |
| `win_rate` | `Float64` | Share of closed trades with `pnl > 0` (break-even counts as a loss) |
| `total_trades` | `Int` | `length(trade_log)`: closed round-trips plus open short entries (long opens are not logged until they close) |
| `equity_curve` | `Vector{Float64}` | Starts with `initial_balance`, then marked-to-market equity after each signal |
| `trade_log` | `Vector{TradeRecord}` | Closed round-trips and open short entries |
| `events` | `Vector{SignalEvent}` | Raw engine events |
| `sharpe_ratio` | `Float64` | Annualized Sharpe ratio |
| `sortino_ratio` | `Float64` | Annualized Sortino ratio |
| `calmar_ratio` | `Float64` | Calmar ratio (annualized return / max drawdown) |

A 10-argument positional `BacktestResult` constructor is kept for backward compatibility; it sets the three ratios to `0.0`.

### TradeRecord

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | `String` | Market symbol |
| `side` | `String` | `string(signal.side)` (`"Buy"` or `"Sell"`); the closing side for closed trades |
| `entry_time` | `Int64` | Timestamp (ns) of the signal that produced the record |
| `price` | `Float64` | Slipped execution price |
| `units` | `Float64` | Entry units (for closed trades) |
| `kelly_fraction` | `Float64` | Kelly fraction of the signal that produced the record |
| `pnl` | `Float64` | Realized PnL net of commissions (0.0 for an open short entry) |
| `is_closed` | `Bool` | `true` for a closed round-trip, `false` for an open short entry |

## print_summary

```julia
print_summary(result)
```

Prints a formatted summary table:

```
═══════════════════════════════════════════
  DendriteTrader Backtest
═══════════════════════════════════════════
  Initial Balance:    $10,000.00
  Final Balance:      $10,450.00
  Total Return:       +4.5%
  Max Drawdown:       -2.1%
  Win Rate:           66.7%
  Total Trades:       3
───────────────────────────────────────────
  Sharpe Ratio:       1.234
  Sortino Ratio:      1.567
  Calmar Ratio:       2.143
═══════════════════════════════════════════
```

## I/O Functions

### load_signals_json

```julia
load_signals_json(path) -> Vector{TradeSignal}
```

Load signals from a JSON file (array of signal dicts).

### load_signals_csv

```julia
load_signals_csv(path) -> Vector{TradeSignal}
```

Load signals from a CSV file. Expected columns: `ticker, side, price, quantity, confidence, timestamp_ns`. Header row is optional (auto-detected by "ticker" in first line).

### export_equity_csv

```julia
export_equity_csv(result, path)
```

Export equity curve to CSV with columns `index,equity`.

### export_trade_log_json

```julia
export_trade_log_json(result, path)
```

Export trade log to JSON array.

## Metrics

Per-period returns come from consecutive equity-curve points (`compute_period_returns`). When prior equity is non-positive, a further fall is recorded as `-1.0`.

### Max Drawdown

Largest `(peak − equity) / peak × 100` over the equity curve, skipping points where the running peak is non-positive.

### Sharpe Ratio

`(mean − rf) / std × sqrt(252 × spd)`, with sample (N−1) standard deviation. `spd` (signals per day) is `n_returns / n_periods` when the span is in calendar days, else `1`. The annual risk-free rate is converted to a per-signal rate: `(1 + r)^(1 / (252 × spd)) − 1`. Returns `0.0` with fewer than 2 returns or near-zero deviation.

### Sortino Ratio

Like Sharpe, but divides by the sample (N−1) downside deviation of `min(r − rf, 0)`.

### Calmar Ratio

`((1 + total_return/100)^(D / n_periods) − 1) / (max_drawdown/100)`, with `D = 365` for calendar-day spans and `252` otherwise. Returns `0.0` when drawdown is ~0 or the account is wiped out (`total_return <= −100`).

### Annualization

`estimate_n_periods`: if the signal timestamps span at least one day, `n_periods` is the rounded number of calendar days. Otherwise it falls back to the number of return periods (one per processed signal).
