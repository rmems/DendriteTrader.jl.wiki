# dYdX Client

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Read-only REST client for dYdX v4 perpetual market data. No API key required for public market data endpoints.

## Quick Example

```julia
using DendriteTrader

client = DydxClient(base_url = "https://indexer.dydx.trade/v4")

price = get_price(client, "BTC-USD")
if price !== nothing
    println("Oracle: \$$(price.oracle_price)")
    println("Mid:    \$$(mid_price(price))")
    println("Spread: $(spread_bps(price)) bps")
end
```

## DydxClient

```julia
DydxClient(; base_url, timeout_s, rate_limit, cache)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_url` | `String` | `"https://indexer.dydx.trade/v4"` | dYdX v4 indexer base URL |
| `timeout_s` | `Float64` | `5.0` | HTTP request timeout in seconds |
| `rate_limit` | `RateLimiter \| Nothing` | `nothing` | Optional rate limiter |
| `cache` | `PriceCache \| Nothing` | `nothing` | Optional price cache |

### Testnet

```julia
client = DydxClient(base_url = "https://indexer.v4testnet.dydx.exchange/v4")
```

## DydxPrice

Struct returned by `get_price`.

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | `String` | Market symbol (e.g. "BTC-USD") |
| `oracle_price` | `Float64` | Oracle price from markets endpoint |
| `best_bid` | `Float64` | Best bid from orderbook |
| `best_ask` | `Float64` | Best ask from orderbook |

### mid_price

```julia
mid_price(p::DydxPrice) -> Float64
```

Mid-price between best bid and ask: `(best_bid + best_ask) / 2.0`.

### spread_bps

```julia
spread_bps(p::DydxPrice) -> Float64
```

Bid-ask spread in basis points: `max(best_ask - best_bid, 0) / max(best_ask, 1e-9) * 10_000`.

## get_price

```julia
get_price(client, ticker) -> Union{DydxPrice, Nothing}
```

Fetch current oracle price and orderbook top for `ticker`. Uses the cache first if one is configured. On a cache miss it makes two HTTP calls, each preceded by `acquire!` when a rate limiter is configured:

1. `GET {base_url}/orderbooks/perpetualMarket/{ticker}`: first bid and first ask (`0.0` if a side is empty).
2. `GET {base_url}/perpetualMarkets?ticker={ticker}`: `oraclePrice` for the ticker. If the ticker is missing from the response, the oracle price falls back to `(best_bid + best_ask) / 2`.

Both requests use `readtimeout = timeout_s`. The result is stored in the cache. Any error other than `InterruptException` is logged with `@warn` and returns `nothing`.

## RateLimiter

Token bucket rate limiter for controlling API call rates. Thread-safe via `ReentrantLock`.

```julia
# Create: 10 requests/sec, burst of 10
limiter = RateLimiter(requests_per_second = 10.0, burst = 10.0)

# Block until a token is available
acquire!(limiter)

# Update rate at runtime
set_rate!(limiter, 20.0)
```

### API

| Function | Description |
|----------|-------------|
| `RateLimiter(; requests_per_second, burst)` | Create a token bucket limiter. Both must be > 0. |
| `acquire!(limiter)` | Block until a token is available. Thread-safe. |
| `set_rate!(limiter, requests_per_second)` | Update the refill rate at runtime. Thread-safe. |

### Integration with DydxClient

```julia
limiter = RateLimiter(requests_per_second = 5.0, burst = 5.0)
client = DydxClient(
    base_url = "https://indexer.dydx.trade/v4",
    rate_limit = limiter,
)
```

## PriceCache

Short TTL cache for dYdX price data. Avoids redundant REST calls when prices are queried frequently. Thread-safe via `ReentrantLock`.

```julia
cache = PriceCache(ttl_s = 5.0)

# Manually store a price
price = DydxPrice("BTC-USD", 65_000.0, 64_990.0, 65_010.0)
put_cached!(cache, "BTC-USD", price)

# Retrieve if fresh (returns nothing if expired)
cached = get_cached(cache, "BTC-USD")

# Check freshness
is_fresh(cache, "BTC-USD")

# Invalidate a single ticker
invalidate!(cache, "BTC-USD")

# Clear all entries
clear!(cache)

# Current entry count
cache_size(cache)
```

### API

| Function | Description |
|----------|-------------|
| `PriceCache(; ttl_s)` | Create a price cache with TTL in seconds (default 5.0). |
| `get_cached(cache, ticker)` | Return cached `DydxPrice` if fresh, `nothing` otherwise. |
| `put_cached!(cache, ticker, price)` | Store a price with current timestamp. |
| `invalidate!(cache, ticker)` | Remove a specific ticker from the cache. |
| `clear!(cache)` | Remove all entries from the cache. |
| `cache_size(cache)` | Return the number of cached entries. |
| `is_fresh(cache, ticker)` | Return `true` if the cached entry is within TTL. |

### Integration with DydxClient

```julia
cache = PriceCache(ttl_s = 10.0)
client = DydxClient(
    base_url = "https://indexer.dydx.trade/v4",
    cache = cache,
)

# get_price will check cache first, then fetch via REST
price = get_price(client, "BTC-USD")
```

### Combined RateLimiter + PriceCache

```julia
limiter = RateLimiter(requests_per_second = 5.0, burst = 5.0)
cache = PriceCache(ttl_s = 10.0)

client = DydxClient(
    base_url = "https://indexer.dydx.trade/v4",
    rate_limit = limiter,
    cache = cache,
)
```
