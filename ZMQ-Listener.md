# ZMQ Listener

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

The ZMQ SUB listener connects to a signal producer (typically a Rust service), validates each JSON message, and runs it through `execute_signal!`.

## Quick Example

```julia
using DendriteTrader

engine = ExecutionEngine(confidence_threshold = Float32(0.85))

t = @async start!(
    engine;
    zmq_endpoint = "tcp://localhost:5555",
    zmq_topic    = "trade.signal",
    on_decision  = decision -> begin
        if decision.executed
            println("Executed: $(decision.signal.ticker) x $(round(decision.position_units, digits=4))")
        else
            println("Rejected: $(decision.reason)")
        end
    end,
)

sleep(60)
stop!(engine)
wait(t)
```

## start!

```julia
start!(engine; zmq_endpoint="tcp://localhost:5555", zmq_topic="",
       account_balance=10_000.0, on_decision=decision -> nothing,
       timeout_s=nothing, reconnect_interval_s=5.0, max_reconnect_attempts=0)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `engine` | `ExecutionEngine` | required | Engine to process signals |
| `zmq_endpoint` | `String` | `"tcp://localhost:5555"` | Endpoint to connect to, e.g. `tcp://…` or `ipc:///tmp/signals.ipc` |
| `zmq_topic` | `String` | `""` | Subscription prefix; `""` receives every message |
| `account_balance` | `Float64` | `10_000.0` | Balance passed to `execute_signal!` |
| `on_decision` | callable | no-op | Called with each `ExecutionDecision` |
| `timeout_s` | `Float64` or `nothing` | `nothing` | Total run time before auto-stop (`nothing` = forever) |
| `reconnect_interval_s` | `Float64` | `5.0` | Wait between reconnect attempts |
| `max_reconnect_attempts` | `Int` | `0` | Stop after this many consecutive reconnects; `0` = unlimited |

`start!` resets `engine.should_stop` to `false` on entry, so an engine can be stopped and started again.

## Message Handling

For each received message:

1. `strip_zmq_topic(msg, zmq_topic)` removes the topic prefix. It measures the prefix in bytes (`ncodeunits`), so multi-byte UTF-8 topics are stripped correctly. If the topic is empty or not a prefix, the full message is used.
2. `JSON.parse` the payload.
3. `validate_signal`. An invalid signal is logged as `[execution] Invalid signal: …` and skipped. No `SignalEvent` is recorded.
4. `TradeSignal(data)` → `execute_signal!(engine, signal, account_balance)` → `on_decision(decision)`.

Errors inside the receive loop are handled by type:

| Error | Behavior |
|-------|----------|
| `ZMQ.TimeoutError` | Normal 1-second receive timeout (`socket.rcvtimeo = 1000`); loop back and re-check `should_stop` / `timeout_s` |
| `ZMQ.StateError` | Transport error; break out and reconnect |
| Anything else (JSON parse, callback, etc.) | `@warn "[execution] Message handling error (not reconnecting)"` and keep listening |

## Reconnection

Each connection attempt builds a new `ZMQ.Context` and `SUB` socket inside a `try` block. The `finally` block always closes both. After a connection ends without a stop or timeout:

- If at least one message was processed on that connection, the reconnect counter resets to 0.
- The counter increments. When `max_reconnect_attempts > 0` and the counter reaches it, the listener stops with a warning.
- Otherwise it waits `reconnect_interval_s` in 0.5-second slices (so `stop!` and `timeout_s` take effect quickly) and reconnects.

The wait is a fixed interval, with no exponential backoff. `ZMQ.connect` succeeds even with no live peer, so a connection only counts as healthy once a message has been processed.

An `InterruptException` raised while connecting is rethrown.

## stop!

```julia
stop!(engine)
```

Sets `engine.should_stop[] = true` and flushes the event log. The listener notices within about one receive timeout (1 s). When `start!` exits it flushes the log again and logs `[execution] ZMQ listener stopped`.

## Graceful Shutdown

```julia
engine = ExecutionEngine(log_file = "events.jsonl")
t = @async start!(engine; zmq_endpoint = "tcp://localhost:5555")
# ... later ...
stop!(engine)
wait(t)
close_log!(engine)
```
