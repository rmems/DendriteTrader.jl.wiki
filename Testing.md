# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Running Tests Locally

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

Or from the Julia REPL:

```julia
] test
```

## Test Structure

```
test/
├── runtests.jl              # main test suite
└── integration/
    └── test_dydx.jl         # dYdX v4 integration tests (gated)
```

### Unit Tests (runtests.jl)

| Test Set | What It Covers |
|----------|---------------|
| `TradeSignal` | Construction from Dict, field values, `passes_gate` |
| `ExecutionEngine — confidence gate` | Signals above/below threshold |
| `ExecutionEngine — position tracking` | Position book updates after execution |
| `fill_rate` | Executed vs. rejected signal ratio |
| `DydxPrice` | `mid_price`, `spread_bps` calculations |
| `Kelly sizing` | `kelly_fraction`, `half_kelly`, `from_confidence`, `risk_tier`, `size_position` |
| `ExecutionEngine — zero-sized rejection` | Zero balance rejection, unit capping |
| `Backtest` | Config constructors, equity curves, PnL, drawdown, Sharpe, Sortino, Calmar, round-trips, re-entries, MTM |
| `ExecutionEngine event persistence` | JSON-lines log append, `truncate`, `close_log!`, flush on `stop!` |
| `load_history resilience` | Missing/empty files, malformed lines, schema-version mismatches |
| `Backtest log_file` | Event trail persistence through `BacktestConfig` / `run_backtest` |

### Integration Tests (test_dydx.jl)

Gated behind `DYDX_INTEGRATION=true` environment variable. Hits the dYdX v4 testnet.

```bash
DYDX_INTEGRATION=true julia --project=. -e 'using Pkg; Pkg.test()'
```

| Test Set | What It Covers |
|----------|---------------|
| `DydxClient construction` | Client field values |
| `get_price — BTC-USD` | Oracle price, bid/ask, mid_price, spread_bps |
| `get_price — ETH-USD` | Second ticker validation |
| `get_price — invalid ticker` | Returns `nothing` for unknown tickers |
| `get_price — timeout` | Returns `nothing` on network failure |
| `rate limiter` | RateLimiter integration with DydxClient |
| `price cache` | PriceCache integration with DydxClient |

## CI Matrix

GitHub Actions CI runs on every push to `main` and on pull requests.

### Test Job

| Julia Version | OS |
|--------------|-----|
| 1.10 | ubuntu-latest |
| 1.11 | ubuntu-latest |
| 1.12 | ubuntu-latest |

### Format Job

JuliaFormatter check on Julia 1.12:

```bash
julia --project=. -e 'using Pkg; Pkg.add("JuliaFormatter"); using JuliaFormatter; format(".", check=true)'
```

### CI Configuration

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        julia-version: ['1.10', '1.11', '1.12']
    # ... setup-julia, cache, buildpkg, runtest

  format:
    # JuliaFormatter check on Julia 1.12
```

## Writing Tests

Tests use `Test.jl` (standard library). Follow these patterns:

```julia
@testset "Feature Name" begin
    @testset "specific behavior" begin
        # setup
        result = some_function(args)
        @test result == expected
        @test isfinite(result)
    end
end
```

### Accessing Internal Functions

Internal functions from the `Backtest` submodule are accessed via the full module path:

```julia
mdd = DendriteTrader.Backtest.compute_max_drawdown
sharpe = DendriteTrader.Backtest.compute_sharpe_ratio
```
