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
               max_position_size, risk_free_rate, slippage_pct, commission_pct,
               log_file)
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `initial_balance` | `Float64` | 10,000 | Starting account balance |
| `confidence_threshold` | `Float32` | 0.85 | Minimum signal confidence to execute |
| `payoff_ratio` | `Float64` | 1.5 | Average win/loss ratio for Kelly sizing |
| `max_position_size` | `Float64` | 10.0 | Hard cap on position units |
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

### Position Handling

- **Open**: New position created on first executed signal for a ticker
- **Same-side re-entry**: Accumulates position units with weighted-average entry, capped at `max_position_size`
- **Close**: Opposite-side signal closes the position; uses opened units (not exit signal's Kelly size)
- **Mark-to-market**: Non-executed signals update the mark price for MTM equity calculation

### Slippage

Adverse market-order slippage: buys fill higher, sells fill lower.

## BacktestResult

| Field | Type | Description |
|-------|------|-------------|
| `config` | `BacktestConfig` | Configuration used |
| `initial_balance` | `Float64` | Starting balance |
| `final_balance` | `Float64` | Ending balance (MTM equity) |
| `total_return` | `Float64` | Total return percentage |
| `max_drawdown` | `Float64` | Maximum drawdown percentage |
| `win_rate` | `Float64` | Fraction of profitable trades (of closed trades) |
| `total_trades` | `Int` | Number of closed round-trips |
| `equity_curve` | `Vector{Float64}` | Balance after each signal |
| `trade_log` | `Vector{TradeRecord}` | All executed trades with PnL |
| `events` | `Vector{SignalEvent}` | Raw engine events |
| `sharpe_ratio` | `Float64` | Annualized Sharpe ratio |
| `sortino_ratio` | `Float64` | Annualized Sortino ratio |
| `calmar_ratio` | `Float64` | Calmar ratio (annualized return / max drawdown) |

### TradeRecord

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | `String` | Market symbol |
| `side` | `String` | "BUY" or "SELL" |
| `entry_time` | `Int64` | Signal timestamp (ns) |
| `price` | `Float64` | Execution price |
| `units` | `Float64` | Position size |
| `kelly_fraction` | `Float64` | Kelly fraction used |
| `pnl` | `Float64` | Realized PnL (0.0 for same-side fills) |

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

### Sharpe Ratio

Annualized using `sqrt(252 * signals_per_day)`. Uses per-signal risk-free rate subtraction so the ratio is independent of signal frequency.

### Sortino Ratio

Like Sharpe but uses downside deviation only. Uses sample (N-1) standard deviation.

### Calmar Ratio

Annualized return / max drawdown. Uses 365-day exponent for calendar-day spans, 252-day for trading-day spans. Returns 0.0 on account wipeout.

### Annualization

When signal timestamps span >= 1 day, annualization uses calendar days. Otherwise falls back to signal count.
