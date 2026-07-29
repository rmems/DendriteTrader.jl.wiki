# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## System Overview

```text
Julia strategy/control-plane        Rust infrastructure             Exchange / ledger
        ↓                                  ↑                              ↑
SNN signal diagnostics -> confidence gate -> Kelly sizing -> paper decision -> corpus-ipc / metabolic-ledger
        |                                                                  |
        +---------------- read-only dYdX market data helpers ---------------+
```

## Module Hierarchy

```text
DendriteTrader (top-level module)
├── SizingModule        # self-contained Kelly sizing submodule
├── Backtest            # paper-trading backtest harness
├── TradeSignal         # signal struct + validation
├── ExecutionEngine     # confidence gate + position tracking
├── DydxClient          # dYdX v4 REST client
├── RateLimiter         # token bucket rate limiter
└── PriceCache          # short TTL price cache
```

### SizingModule

Self-contained Kelly position sizing. Can be imported independently without pulling in ZMQ, HTTP, or the full execution engine:

```julia
include("src/sizing/SizingModule.jl")
using .SizingModule
```

### Backtest

Paper-trading harness that replays `Vector{TradeSignal}` through the `ExecutionEngine`. Computes Sharpe, Sortino, Calmar, max drawdown, and win rate. Supports JSON/CSV import and equity/trade-log export.

## Repository Boundary

DendriteTrader is scoped as the Julia-side control-plane layer:

| DendriteTrader.jl Owns | DendriteTrader.jl Does NOT Own |
|------------------------|-------------------------------|
| `TradeSignal`, confidence gating, `ExecutionDecision` | `GhostWallet`-like persistent accounting state |
| Kelly sizing proposals (`kelly_fraction`, `from_confidence`, `PositionSize`) | Win rate, realized PnL, portfolio position tracking |
| dYdX v4 REST client (read-only market data) | Deterministic HFT execution loops |
| ZMQ SUB consumer — signal -> decision only | Venue-critical paths |

### Ownership Split with metabolic-ledger

| Repo | Owns |
|------|------|
| **DendriteTrader.jl** | `TradeSignal`, confidence gate, Kelly sizing proposals, dYdX v4 REST client, ZMQ SUB consumer — **signal -> decision only** |
| **metabolic-ledger** | `GhostWallet`, buy/sell state transitions, ATP energy, `GhostTradeLog`, realized PnL, win/loss tracking — **persistent accounting** |

## Ecosystem

DendriteTrader is designed to remain composable with the broader Julia finance ecosystem:

- **Miletus.jl** — complex financial contract modeling
- **LimitOrderBook.jl** — high-frequency limit order book simulations
- **DendriteTrader.jl** — neural signal control-plane, paper-trading decisions, sizing helpers

## Data Flow

1. **Signal Ingestion** — ZMQ SUB socket receives JSON from Rust nervous system
2. **Validation** — `validate_signal` checks required fields and value ranges
3. **Confidence Gate** — `passes_gate` filters signals below threshold
4. **Kelly Sizing** — `size_position` maps confidence to position units
5. **Position Tracking** — engine updates in-memory position book
6. **Decision Output** — `ExecutionDecision` returned with sizing and latency data
