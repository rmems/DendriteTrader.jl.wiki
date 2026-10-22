# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

DendriteTrader has two halves that share one package:

1. **Signal-to-decision control plane.** Signals come in as JSON over ZMQ (or are built in code or loaded for a backtest). They pass a confidence gate, get a Kelly size, pass a position cap and a portfolio exposure cap, and update an in-memory paper position book.
2. **Market-microstructure research pipeline.** Offline integer-tick L2 replay produces book snapshots. Those become causal features, labels, and walk-forward splits. Baseline forecast models and a spike encoder run on top.

The two halves are not wired to each other in code. `Forecast.probabilities` are class probabilities, and the code's docstring says they are "not a calibrated win probability for position sizing".

## Module Hierarchy

Everything is re-exported from the top-level `DendriteTrader` module (`src/DendriteTrader.jl`). Submodules are included in this order:

```text
DendriteTrader                      src/DendriteTrader.jl
├── SizingModule                    src/sizing/SizingModule.jl      Kelly sizing (self-contained)
├── TradeSide enum (Buy/Sell/Neutral)
├── Market                          src/market/                     L2 events, order book, replay
│   ├── Events.jl                   BookSide, MarketEvent, BookDelta, TradePrint, BookSnapshot
│   ├── OrderBook.jl                ReplayPolicy, ReplaySession, OrderBookState, apply!, snapshot
│   └── Replay.jl                   replay!, load_session_jsonl
├── Features                        src/features/                   causal dataset layer
│   ├── Microstructure.jl           FeatureRow, FeatureFrame, microstructure_features
│   ├── Normalization.jl            RollingZScore, fit!, transform!, normalization_parameters
│   └── Labels.jl                   MovementLabel, MovementTarget, label_event_horizon
├── Experiments                     src/experiments/Splits.jl       ChronologicalSplit, walk_forward_splits
├── Models                          src/models/                     ForecastHorizon, Forecast, baselines
├── Spikes                          src/spikes/                     AbstractSpikeEncoder, DeltaEncoder, SpikeFrame
├── Simulation                      src/simulation/                 simulate!, latency/feed clocks, fills, PaperPortfolio, parity (#106)
├── (top level)                     TradeSignal, validate_signal, ExecutionEngine, ExecutionDecision,
│                                   SignalEvent, load_config, load_history, DydxClient, RateLimiter,
│                                   PriceCache, start!/stop! (ZMQ listener)
└── Backtest                        src/backtest/Backtest.jl        paper-trading harness + metrics
```

`reset_state!` is declared once at the top level and extended by both `Models` and `Spikes`. `fit!` is defined in `Features` (for `RollingZScore`) and extended by `Models` (for forecast models).

### SizingModule

Self-contained Kelly sizing. It has no dependency on ZMQ, HTTP, or the engine, so it can be loaded on its own:

```julia
include("src/sizing/SizingModule.jl")
using .SizingModule
```

See [Kelly Sizing](Kelly-Sizing.md).

## Control Plane: Signal → Decision

`execute_signal!(engine, signal, account_balance)` runs these checks in order. Each rejection records a `SignalEvent` (and appends it to the JSON-lines log when `log_file` is set) and returns an `ExecutionDecision` with `executed = false`.

```mermaid
flowchart TD
    ZMQ["ZMQ SUB message<br/>(start!)"] --> Strip["strip_zmq_topic"]
    Strip --> Parse["JSON.parse"]
    Parse --> Validate{"validate_signal"}
    Validate -- "error string" --> Warn["@warn and skip<br/>(no event)"]
    Validate -- "nothing" --> Build["TradeSignal(dict)"]
    Code["TradeSignal built in code<br/>or loaded by Backtest"] --> Exec
    Build --> Exec["execute_signal!"]
    Exec --> Gate{"confidence >=<br/>confidence_threshold?"}
    Gate -- no --> R1["gate_reject"]
    Gate -- yes --> Neutral{"side == Neutral?"}
    Neutral -- yes --> R2["neutral_reject"]
    Neutral -- no --> Size{"size_position<br/>(Kelly units) valid?"}
    Size -- "ArgumentError" --> R5["sizing_reject<br/>invalid_sizing_input:"]
    Size -- yes --> Units["units = Kelly units<br/>or position_units_override"]
    Units --> Cap{"units > max_position_size, or projected<br/>ticker notional > max_position_fraction × balance?"}
    Cap -- "yes (override throws ArgumentError)" --> R6["max_position_reject"]
    Cap -- no --> Zero{"units <= 0?"}
    Zero -- yes --> R3["zero_reject"]
    Zero -- no --> Port{"projected gross notional<br/>> max_portfolio_exposure?"}
    Port -- yes --> R4["portfolio_reject"]
    Port -- no --> Book["update positions and last_prices"]
    Book --> Ok["executed event"]
    R1 & R2 & R3 & R4 & R5 & R6 & Ok --> Log["events vector<br/>+ optional JSON-lines log"]
    Ok --> Decision["ExecutionDecision"]
```

The ZMQ listener calls `on_decision(decision)` for every signal that passes validation. See [Execution Engine](Execution-Engine.md) and [ZMQ Listener](ZMQ-Listener.md).

## Research Pipeline: Events → Forecasts and Spikes

```mermaid
flowchart LR
    JSONL["session.jsonl<br/>book_delta / trade_print"] --> Load["load_session_jsonl"]
    Load --> Session["ReplaySession"]
    Session --> Replay["replay!(OrderBookState, session)"]
    Replay --> Snaps["Vector{BookSnapshot}"]
    Snaps --> Feat["microstructure_features"]
    Snaps --> Label["label_event_horizon"]
    Feat --> Frame["FeatureFrame"]
    Label --> Targets["Vector{MovementTarget}"]
    Frame --> Z["RollingZScore<br/>fit! on train, transform!"]
    Splits["walk_forward_splits<br/>(index ranges)"] -.-> Z
    Splits -.-> Fit
    Frame --> Fit["fit!(model, frame, targets)"]
    Targets --> Fit
    Fit --> Pred["predict!(model, frame, ForecastHorizon)"]
    Pred --> Fc["Vector{Forecast}<br/>(Down, Flat, Up)"]
    Frame --> Enc["encode!(DeltaEncoder, frame)"]
    Enc --> Spk["SpikeFrame"] --> Dens["spike_density"]
```

`walk_forward_splits` returns index ranges only. Slicing the frame and targets by those ranges is up to the caller. See [Market Replay](Market-Replay.md) and [Research Pipeline](Research-Pipeline.md).

`docs/src/experiments.md` describes a longer target pipeline (`spike encoder -> forecast model -> calibration -> policy -> paper simulator -> evidence artifacts`). Since #106 (`5553736`) the policy and paper-simulator stages exist: `ForecastPolicy` turns forecasts into long/flat IOC orders, and `simulate!` runs them through the latency-aware paper simulator (see [Paper Simulation](Paper-Simulation.md)). There is still no calibration step, no spiking (LIF) model, and no evidence-artifact/manifest writer (plan Tasks 6-7). The models are the three non-SNN baselines (`StationaryModel`, `ImbalanceRule`, `RidgeClassifier`).

## Repository Boundary

The module docstring in `src/DendriteTrader.jl` declares the boundary:

| DendriteTrader.jl owns | DendriteTrader.jl does NOT own |
|------------------------|-------------------------------|
| `TradeSignal`, confidence gating, `ExecutionDecision` | `GhostWallet`-like persistent accounting state |
| Kelly sizing proposals (`kelly_fraction`, `from_confidence`, `PositionSize`, `size_position`) | Win rate, realized PnL, portfolio position tracking |
| dYdX v4 REST client (read-only market data) | Deterministic low-latency execution loops (Rust, e.g. `corpus-ipc`) |
| ZMQ SUB consumer: signal → decision only | |

Two caveats visible in the code:

- The engine does keep an in-memory paper position book (`positions`, `last_prices`) and computes gross notional exposure with `portfolio_risk`. Nothing is persisted except the optional event log.
- The `Backtest` harness computes paper realized PnL and win rate for its own report. Persistent accounting still belongs to `metabolic-ledger`.
- `Simulation.PaperPortfolio` is an integer evaluation state that, in `:long_flat` mode, mirrors the `metabolic-ledger` accounting contract and is checked against vendored `metabolic-ledger.parity.v1` fixtures. It is not an authoritative ledger.

| Repo | Owns |
|------|------|
| **DendriteTrader.jl** | `TradeSignal`, confidence gate, Kelly sizing proposals, dYdX v4 REST client, ZMQ SUB consumer: **signal → decision only** |
| **metabolic-ledger** | `GhostWallet`, buy/sell state transitions, ATP energy, `GhostTradeLog`, realized PnL, win/loss tracking: **persistent accounting** |

## Ecosystem

The README says DendriteTrader is meant to stay composable with the wider Julia finance ecosystem. It names `Miletus.jl` (financial contracts) and `LimitOrderBook.jl` (limit order book simulation). Neither is a dependency.

## Thread Safety

- `ExecutionEngine.should_stop` is a `Threads.Atomic{Bool}`. Event-log writes are serialized with `log_lock` (`ReentrantLock`).
- `RateLimiter` and `PriceCache` guard their state with a `ReentrantLock`.
- `REVIEW.md` asks reviewers to check that shared mutable state uses `ReentrantLock` or `Threads.Atomic`.
