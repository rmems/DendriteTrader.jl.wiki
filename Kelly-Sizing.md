# Kelly Sizing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

DendriteTrader folds the former standalone SpikeKelly sizing helpers into the main package. The sizing API maps neural confidence scores and trade statistics to Kelly or fractional-Kelly capital allocations.

## Quick Example

```julia
using DendriteTrader

fraction = kelly_fraction(win_rate = 0.55, avg_win = 8.50, avg_loss = 5.20)
half = half_kelly(0.60, 1.5)
confidence_fraction = from_confidence(confidence = 0.90, payoff_ratio = 1.5)

position = size_position(
    confidence      = 0.90,
    price           = 100.0,
    account_balance = 10_000.0,
    payoff_ratio    = 1.5,
)

println(position.units)           # asset units to trade
println(position.kelly_fraction)  # fraction of account committed
println(position.risk)            # Moderate
```

## API Reference

### kelly_fraction

```julia
kelly_fraction(; win_rate, avg_win, avg_loss) -> Float64
```

Compute a conservative half-Kelly position fraction from historical trade statistics: `b = avg_win / avg_loss`, `full = (p·b − q) / b`, output capped to `[0.0, 0.20]` (sizing policy: a negative edge returns `0.0`). Inputs are validated, not coerced: `win_rate` must be finite and in `[0, 1]`, `avg_win` and `avg_loss` finite and `> 0`, and the ratio `avg_win / avg_loss` finite and `> 0`; otherwise it throws `ArgumentError`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `win_rate` | `Real` | Fraction of trades that were profitable (0.0-1.0) |
| `avg_win` | `Real` | Average profit of winning trades |
| `avg_loss` | `Real` | Average loss of losing trades (absolute value) |

```julia
f = kelly_fraction(win_rate = 0.55, avg_win = 8.50, avg_loss = 5.20)
# f is capped to [0.0, 0.20]

f_bad = kelly_fraction(win_rate = 0.40, avg_win = 1.0, avg_loss = 2.0)
# f_bad == 0.0 (negative edge)
```

### half_kelly

```julia
half_kelly(p, b) -> Float64
```

Compute the half-Kelly fraction for win probability `p` and payoff ratio `b`. `p` must be finite and in `[0, 1]` and `b` finite and `> 0`, else `ArgumentError`. The result is capped to `[0.0, 1.0]`. The `0.20` cap applies only to `kelly_fraction`.

```julia
hk = half_kelly(0.60, 1.5)
# full = (p * b - (1-p)) / b; result = clamp(full * 0.5, 0.0, 1.0)
```

### from_confidence

```julia
from_confidence(; confidence, payoff_ratio=1.5) -> Float64
```

Map neural confidence `[0, 1]` directly to a half-Kelly position fraction. `payoff_ratio` is interpreted as an odds-style average win/loss ratio. It delegates to `half_kelly`, so an out-of-range confidence or a non-positive payoff ratio throws `ArgumentError`.

```julia
f = from_confidence(confidence = 0.90, payoff_ratio = 1.5)
```

### RiskTier

```julia
@enum RiskTier Aggressive Moderate Conservative Minimal
```

Qualitative risk classification derived from neural confidence.

| Tier | Confidence Range |
|------|-----------------|
| `Aggressive` | >= 0.95 |
| `Moderate` | >= 0.85 |
| `Conservative` | >= 0.70 |
| `Minimal` | < 0.70 |

### risk_tier

```julia
risk_tier(confidence) -> RiskTier
```

Classify neural confidence into a qualitative risk tier.

```julia
risk_tier(0.97)  # Aggressive
risk_tier(0.90)  # Moderate
risk_tier(0.75)  # Conservative
risk_tier(0.50)  # Minimal
```

### PositionSize

Result struct from `size_position`.

| Field | Type | Description |
|-------|------|-------------|
| `units` | `Float64` | Number of asset units to trade |
| `kelly_fraction` | `Float64` | Fraction of account balance committed |
| `confidence` | `Float64` | Original neural confidence input |
| `risk` | `RiskTier` | Qualitative risk tier |
| `account_risk_pct` | `Float64` | Percentage of account balance committed |

### size_position

```julia
size_position(; confidence, price, account_balance, payoff_ratio=1.5, kelly_scalar=0.5) -> PositionSize
```

Compute full position sizing from neural confidence: `k = clamp(full_kelly × kelly_scalar, 0.0, 1.0)`, `units = k × account_balance / price`. Invalid inputs throw `ArgumentError` instead of returning a zero-sized position: `price`, `account_balance`, and `payoff_ratio` must be finite and `> 0`, `confidence` finite and in `[0, 1]`, `kelly_scalar` finite and `>= 0`, and the derived unit count finite. `kelly_scalar = 0` is valid and gives zero units. `ExecutionEngine` calls this with the default `kelly_scalar = 0.5`, turns an `ArgumentError` into a `sizing_reject`, and rejects (never shrinks) units over its position caps.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `confidence` | `Real` | required | Neural confidence [0, 1] |
| `price` | `Real` | required | Asset price in USD |
| `account_balance` | `Real` | required | Account balance in USD |
| `payoff_ratio` | `Real` | 1.5 | Average win/loss ratio |
| `kelly_scalar` | `Real` | 0.5 | Fraction of full Kelly to use |

```julia
pos = size_position(confidence = 0.90, price = 100.0, account_balance = 10_000.0)
pos.units            # ≈ 41.67  (k × balance / price)
pos.kelly_fraction   # ≈ 0.4167 (full Kelly 0.8333 × kelly_scalar 0.5)
pos.risk             # Moderate
pos.account_risk_pct # ≈ 41.67
```

## Migration from SpikeKelly

The standalone SpikeKelly package is superseded by DendriteTrader's integrated sizing API. Function names are preserved:

```julia
# Before
using SpikenautKelly

# After
using DendriteTrader
```

Functions available: `kelly_fraction`, `half_kelly`, `from_confidence`, `risk_tier`, `size_position`.
