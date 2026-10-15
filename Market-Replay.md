# Market Replay

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

The `Market` submodule (`src/market/`) is an offline, deterministic, integer-tick L2 replay kernel for one venue and one instrument at a time. It is separate from the live dYdX REST client. Everything listed here is re-exported from `DendriteTrader`.

## Quick Example

```julia
using DendriteTrader

session   = load_session_jsonl("test/fixtures/book_session.jsonl")
book      = OrderBookState(session.venue, session.instrument)
snapshots = replay!(book, session)        # Vector{BookSnapshot}, one per event

best_bid(book)      # 100 => 10
best_ask(book)      # 102 => 12
spread_ticks(book)  # 2
```

(Values are what `test/market_replay.jl` expects after replaying the six-event fixture.)

## Event Types

All prices are integer `price_ticks` and all sizes are integer units. Floating-point prices are deliberately kept out of this boundary.

```julia
@enum BookSide Bid=1 Ask=2
abstract type MarketEvent end
```

### BookDelta <: MarketEvent

| Field | Type | Rule |
|-------|------|------|
| `venue` | `Symbol` | non-empty |
| `instrument` | `String` | non-empty |
| `exchange_ts_ns` | `Int64` | `> 0` |
| `receive_ts_ns` | `Int64` | `> 0` and `>= exchange_ts_ns` |
| `sequence` | `Int64` | `> 0` |
| `side` | `BookSide` | `Bid` or `Ask` |
| `price_ticks` | `Int64` | `> 0` |
| `size_delta` | `Int64` | non-zero, signed; a level that reaches 0 is removed |

### TradePrint <: MarketEvent

Same identity and clock fields, plus `aggressor_side::TradeSide` (must be `Buy` or `Sell`), `price_ticks > 0`, and `size > 0`. A trade print advances event time and sequence but does not change book depth.

### BookSnapshot

A price-sorted copy of the book after one event: `venue`, `instrument`, `exchange_ts_ns`, `receive_ts_ns`, `sequence`, `bids` (descending), `asks` (ascending), each a `Vector{Pair{Int64,Int64}}` of `price_ticks => size`. Snapshots compare with `==` field by field.

## Order Book State

```julia
OrderBookState(venue::Symbol, instrument::AbstractString)
```

Mutable bid/ask `Dict{Int64,Int64}` plus the last applied clocks and sequence.

| Function | Description |
|----------|-------------|
| `apply!(book, event; policy=ReplayPolicy())` | Validate and apply one `BookDelta` or `TradePrint`. On failure the book is unchanged |
| `snapshot(book; depth=typemax(Int))` | Copy up to `depth` levels per side as a `BookSnapshot` |
| `best_bid(book)` / `best_ask(book)` | `price_ticks => size`, or `nothing` for an empty side |
| `spread_ticks(book)` | `best_ask − best_bid` in ticks, or `nothing` until both sides exist |

`apply!` throws `ArgumentError` when:

- venue or instrument differs from the book
- `sequence` does not increase, or there is a sequence gap (unless the policy allows gaps)
- exchange or receive timestamp moves backward (equal timestamps are fine when the sequence increases)
- a level's depth would go negative
- a bid would be priced above the best ask, or an ask below the best bid (crossing)

## Replay

```julia
ReplayPolicy(; allow_sequence_gaps=false)
ReplaySession(events; policy=ReplayPolicy())
replay!(book, events; policy=ReplayPolicy(), depth=typemax(Int)) -> Vector{BookSnapshot}
replay!(book, session::ReplaySession; depth=typemax(Int))         -> Vector{BookSnapshot}
```

- `ReplaySession` is an `AbstractVector{MarketEvent}` holding a copy of the events. It must be non-empty, single-venue, and single-instrument, and it carries its `ReplayPolicy`.
- `replay!` is transactional. It applies the batch to a scratch copy and commits to `book` only if every event succeeds. Any invalid event leaves `book` exactly as it was.
- The session form also checks that the session's venue and instrument match the book.

## JSONL Input

```julia
load_session_jsonl(path; policy=ReplayPolicy()) -> ReplaySession
```

One JSON object per line. Blank lines are skipped. Any bad line raises `ArgumentError("invalid event at line N: …")`.

```json
{"type":"book_delta","venue":"SIM","instrument":"XYZ","exchange_ts_ns":1000,"receive_ts_ns":1010,"sequence":1,"side":"BID","price_ticks":100,"size_delta":10}
{"type":"trade_print","venue":"SIM","instrument":"XYZ","exchange_ts_ns":1002,"receive_ts_ns":1013,"sequence":4,"aggressor_side":"BUY","price_ticks":102,"size":3}
```

| Field | Notes |
|-------|-------|
| `type` | `"book_delta"` or `"trade_print"` |
| `venue` | Must be a known venue string. At this commit the only entry is `"SIM"` → `:SIM` |
| `side` | `"BID"` or `"ASK"` (book deltas) |
| `aggressor_side` | `"BUY"` or `"SELL"` (trade prints) |
| integer fields | Must be JSON integers (booleans rejected) |

## Related

- [Research Pipeline](Research-Pipeline.md): turning snapshots into features, labels, and forecasts
- [Architecture](Architecture.md): where replay fits in the package
