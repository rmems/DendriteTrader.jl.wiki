# ZMQ Listener

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

The ZMQ SUB listener connects to a signal producer (typically a Rust service) and processes incoming JSON trade signals through the `ExecutionEngine`.

## Quick Example

```julia
using DendriteTrader

engine = ExecutionEngine(confidence_threshold = Float32(0.85))

# Run in background task
t = @async start!(
    engine;
    zmq_endpoint = "tcp://localhost:5555",
    on_decision = decision -> begin
        if decision.executed
            println("Executed: $(decision.signal.ticker) x $(round(decision.position_units, digits=4))")
            println("  Latency: $(decision.latency_ns) ns")
            println("  Kelly fraction: $(round(decision.kelly_fraction, digits=4))")
        else
            println("Rejected: $(decision.reason)")
        end
    end,
)

# Stop after 60 seconds
sleep(60)
stop!(engine)
```

## start!

```julia
start!(engine; zmq_endpoint, account_balance, on_decision, timeout_s)
```

Start the ZMQ SUB listener loop.

### Arguments

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `engine` | `ExecutionEngine` | required | Engine instance |
| `zmq_endpoint` | `String` | `"tcp://localhost:5555"` | ZMQ endpoint to connect to |
| `account_balance` | `Float64` | `10_000.0` | Account size for Kelly sizing |
| `on_decision` | `Function` | no-op | Callback `(ExecutionDecision) -> Nothing` |
| `timeout_s` | `Float64 \| Nothing` | `nothing` | Auto-stop after N seconds (nothing = run forever) |

### Endpoint Formats

- TCP: `"tcp://localhost:5555"` or `"tcp://192.168.1.100:5555"`
- IPC: `"ipc:///tmp/signals.ipc"`
- Inproc: `"inproc://signals"`

### Topic Filtering

The listener subscribes to all topics (`ZMQ.subscribe(socket, "")`). To filter by topic prefix, modify the subscription before the loop or use a custom wrapper:

```julia
# Subscribe only to BTC signals (topic prefix filtering)
ctx = ZMQ.Context()
socket = ZMQ.Socket(ctx, ZMQ.SUB)
ZMQ.subscribe(socket, "BTC")  # only messages starting with "BTC"
```

## stop!

```julia
stop!(engine)
```

Signal the engine to stop its ZMQ listener loop. Call this from another task or thread to gracefully shut down `start!`. Uses `Threads.Atomic{Bool}` for thread-safe signaling.

```julia
# From another task
stop!(engine)
```

## Reconnection

The listener uses a 1-second receive timeout (`ZMQ.set_rcvtimeo(socket, 1000)`) so it can check `engine.should_stop` periodically. If the ZMQ endpoint is unavailable, the listener will log a warning and retry on the next receive cycle.

For production use, consider wrapping `start!` in a retry loop:

```julia
while true
    try
        start!(engine; zmq_endpoint="tcp://signal-producer:5555")
    catch e
        e isa InterruptException && rethrow()
        @warn "Listener crashed, restarting in 5s" exception=e
        sleep(5)
    end
    engine.should_stop[] && break
end
```

## Signal Validation

Every incoming JSON message is validated via `validate_signal` before processing. Invalid signals are logged as warnings and skipped:

```
[execution] Invalid signal: confidence must be in [0.0, 1.0], got: 1.5
```

## Graceful Shutdown

```julia
engine = ExecutionEngine()

t = @async start!(engine; zmq_endpoint="tcp://localhost:5555")

# ... later ...
stop!(engine)
wait(t)  # wait for clean exit
```

The listener closes the ZMQ socket and context in a `finally` block, ensuring cleanup even on errors.
