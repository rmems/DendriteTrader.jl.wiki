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
├── runtests.jl              # main suite; includes the files below
├── models.jl                # forecast contracts and CPU baselines
├── spikes.jl                # delta spike encoder
├── market_replay.jl         # L2 replay API, validation, JSONL loading, transactional replay
├── features.jl              # causal features, labels, training-fitted normalization
├── leakage.jl               # leakage canaries, numeric edge cases, walk-forward splits
├── simulation.jl            # paper simulator: clocks, fills, leakage, FIFO oracle, reconciliation, parity (#106)
├── leakage_splits_labels.jl # split/label leakage canaries with leaky controls (#108)
├── fixtures/
│   ├── book_session.jsonl   # six SIM/XYZ replay events
│   └── metabolic_ledger_parity_v1/  # vendored parity.v1 fixtures + PROVENANCE.json (re-vendor, never edit)
└── integration/
    └── test_dydx.jl         # dYdX v4 integration tests (gated)
```

`runtests.jl` includes `models.jl` and `spikes.jl` at the top, and `integration/test_dydx.jl`, `market_replay.jl`, `features.jl`, `leakage.jl`, `simulation.jl`, and `leakage_splits_labels.jl` at the end.

### Unit Tests (runtests.jl)

| Test Set | What It Covers |
|----------|---------------|
| `TradeSignal` | Construction from Dict, field values, `passes_gate` |
| `latency_ns supports deterministic observation time` | Two-argument `latency_ns` |
| `validate_signal` | Missing fields, empty ticker, bad side, Bool/NaN/Inf rejection, ranges |
| `ExecutionEngine — confidence gate` / `position tracking` | Gate behavior and position book updates |
| `fill_rate` | Executed vs. total ratio |
| `DydxPrice` | `mid_price`, `spread_bps` |
| `Kelly sizing` | `kelly_fraction`, `half_kelly`, `from_confidence`, `risk_tier`, `size_position` |
| `ExecutionEngine — zero-sized rejection and capped units` | Zero balance rejection, unit capping |
| `ExecutionEngine — portfolio exposure cap` | `max_portfolio_exposure`, `portfolio_reject`, `portfolio_risk` |
| `PriceCache`, `RateLimiter` | Cache TTL/eviction and token-bucket behavior |
| `Sell and Neutral signals` | Shorts, neutral rejects |
| `Backtest` | Config, equity curves, PnL, drawdown, Sharpe, Sortino, Calmar, round-trips, re-entries, MTM |
| `strip_zmq_topic …` / `ZMQ topic filtering` | ASCII and multi-byte UTF-8 topic stripping |
| `ExecutionEngine event persistence` | JSON-lines append, `truncate`, `close_log!`, flush on `stop!` |
| `ExecutionEngine configuration files` | `load_config` for TOML/YAML, validation errors |
| `load_history resilience` | Missing/empty files, malformed lines, schema-version mismatches |
| `Backtest log_file` | Event trail persistence through `BacktestConfig` / `run_backtest` |

### Research Tests

| File | Test Sets |
|------|-----------|
| `market_replay.jl` | Market replay API, event validation, JSONL fixture loading, deterministic L2 replay, ordering and state integrity |
| `features.jl` | Causal feature API, hand-derived features, contiguous sequences, label horizons, training-fitted normalization |
| `leakage.jl` | Normalization and label leakage canaries, Int64/Float64/BigFloat edge cases, embargoed walk-forward splits |
| `leakage_splits_labels.jl` | Walk-forward splits checked by event sequence (feature frames with skipped events, row tables with several rows per event); `RidgeClassifier` parameters independent of rows and labels past the training frame; `MovementTarget` cannot reach `predict!`, `encode!`, `transform!`, sizing, or signal-execution APIs. Each canary has a deliberately leaky control. Two `@test_broken` assertions document a known gap (see below). |
| `models.jl` | `Forecast` validation, fit/predict/reset for all three baselines, no look-ahead in training targets |
| `spikes.jl` | `DeltaEncoder` counts, saturation, threshold, reset, cross-call ordering, `spike_density` |
| `simulation.jl` | "Paper simulation (RM-1864)": input contracts, separate clocks, taker/passive/partial fills, cancel latency, deterministic hashes, eleven numbered leakage testsets, randomized price-time FIFO oracle, zero-latency labelling, per-event reconciliation, stale/missing marks, parity.v1 fixtures and round-trip. See [Paper Simulation](Paper-Simulation.md). |

### Integration Tests (test_dydx.jl)

Gated behind `DYDX_INTEGRATION=true`; otherwise the testset logs a skip message. It uses the dYdX v4 **testnet** indexer (`https://indexer.v4testnet.dydx.exchange/v4`).

```bash
DYDX_INTEGRATION=true julia --project=. -e 'include("test/integration/test_dydx.jl")'
```

| Test Set | What It Covers |
|----------|---------------|
| `DydxClient construction` | Client field values |
| `get_price — BTC-USD` | Oracle price, bid/ask, `mid_price`, `spread_bps` |
| `get_price — ETH-USD` | Second ticker |
| `get_price — invalid ticker` | Returns `nothing` |
| `get_price — timeout/network failure returns nothing` | Unroutable host with a tiny timeout |
| `rate limiter` | `RateLimiter` with `DydxClient` |
| `price cache` | `PriceCache` with `DydxClient` |

## CI Workflows

All workflows pin actions by SHA and use Julia **1.13**. `Project.toml` compat is `julia = "1.10"`, but CI no longer runs a multi-version matrix.

| Workflow | Trigger | Jobs |
|----------|---------|------|
| `ci.yml` | push to `main` or `release/*`, pull requests | `Test (Julia 1.13)` (buildpkg + runtest); `JuliaFormatter` (non-mutating check, fails on unformatted code) |
| `docs.yml` | push to `main`, pull requests | Build docs on PRs (`DOCUMENTER_TEST=true`); build and deploy on `main` |
| `integration.yml` | daily cron `23 6 * * *` (06:23 UTC, 1:23 AM CT), manual dispatch | dYdX v4 integration test with `DYDX_INTEGRATION=true` |

Format check. Since #107 ([`b8f0e10`](https://github.com/rmems/DendriteTrader.jl/commit/b8f0e10)) the `JuliaFormatter` job is a real gate: JuliaFormatter 2.x ignores `check=true` (it reformatted in place and exited 0), so CI now installs JuliaFormatter `2.x` into a temporary environment and exits 1 when `format("."; overwrite = false)` returns `false`. The local equivalents from `AGENTS.md`:

```bash
# Check (non-mutating; temp env, so Project.toml is untouched)
julia -e 'using Pkg; Pkg.activate(temp=true); Pkg.add(name="JuliaFormatter", version="2"); using JuliaFormatter; exit(format("."; overwrite=false) ? 0 : 1)'

# Apply formatting in place
julia -e 'using Pkg; Pkg.activate(temp=true); Pkg.add(name="JuliaFormatter", version="2"); using JuliaFormatter; format(".")'
```

Don't use `check=true`. `.JuliaFormatter.toml` sets `style = "default"`, `indent = 4`, `margin = 100`.

### Known gap: row-denominated embargo

`walk_forward_splits` (`src/experiments/Splits.jl`) counts `embargo` and `max_horizon` in row positions, not event sequences. When several rows share an exchange event, an event-denominated horizon under-embargoes. `test/leakage_splits_labels.jl` documents this with two `@test_broken` assertions that must be flipped to `@test` once splits become sequence-aware or reject duplicate sequences; scaling the row embargo by rows-per-event removes the overlap (#108, [`5c3f26c`](https://github.com/rmems/DendriteTrader.jl/commit/5c3f26c)).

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
