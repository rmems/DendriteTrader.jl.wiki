# Paper Simulation

Written from the code at `main` @ [`5553736`](https://github.com/rmems/DendriteTrader.jl/commit/5553736) (#106, RM-1864, 2026-10-21). Source: `src/simulation/` (module `DendriteTrader.Simulation`, re-exported from `src/DendriteTrader.jl`); narrative docs: `docs/src/experiments.md` § "Latency-aware paper simulation".

`simulate!` replays one `ReplaySession` as a deterministic, event-driven **paper** simulation. It never submits orders, reads credentials, or touches a network. Fills are hypothetical inferences from L2 data, not observed executions, and imply no matching-engine or market-impact realism. `PaperPortfolio` is an evaluation state, not an authoritative ledger; persistent accounting still belongs to `metabolic-ledger`.

## Files

| File | Contents |
| --- | --- |
| `Simulation.jl` | `SimulationConfig`, `DecisionContext`, `DecisionRecord`, `LedgerPoint`, `SimulationMetrics`, `SimulationResult`, `simulate!`, `ForecastPolicy` |
| `Orders.jl` | `OrderIntent`, `CancelIntent`, `RiskLimits`, `PaperOrder`, `OpenOrderView` |
| `Latency.jl` | `FixedLatency`, `AbstractFeedDelay`, `ReceiveTimestampFeed`, `FixedFeedDelay`, `activation_time`, `cancel_effective_time`, `available_time` |
| `Fills.jl` | `FeeSchedule`, `fill_fee`, `L2QueueApproximation`, `Fill` |
| `Portfolio.jl` | `ParityScale`, `PortfolioError`, `AuditRow`, `PaperPortfolio`, `apply_fill!`, `record_non_fill!`, `unrealized_pnl`, `weighted_cost_basis_ticks`, `reconciles` |
| `Metrics.jl` | metrics, `decision_records`, `fill_records`, `reconciliation_errors`, result hash |
| `Parity.jl` | `PARITY_SCHEMA_ID = "metabolic-ledger.parity.v1"`, `load_parity_fixture`, `run_parity_fixture`, `parity_document` |

## Flow

```mermaid
flowchart LR
  S["ReplaySession"] --> V["venue book (all events)"]
  S --> F["feed delay: ReceiveTimestampFeed or FixedFeedDelay"]
  F --> O["observed book + microstructure_features"]
  O --> C["DecisionContext"]
  C --> D["decide(ctx)"]
  D --> R["RiskLimits check at decision time"]
  R --> A["activation = decision + order_entry_ns"]
  A --> Q["L2QueueApproximation fills (>= activation)"]
  V --> Q
  Q --> P["PaperPortfolio + FeeSchedule, reconciled every step"]
  P --> Res["SimulationResult (assumptions, records, ledger, audit, metrics, result_hash)"]
```

Events at the same time are ordered venue, then activation, then cancel, then observation, then by id (recorded in `assumptions`).

## Calling it

```julia
simulate!(portfolio::PaperPortfolio, session::ReplaySession, decide;
          config::SimulationConfig) -> SimulationResult
```

- `SimulationConfig(; latency::FixedLatency, feed = ReceiveTimestampFeed(), fill_model = L2QueueApproximation(), fees = FeeSchedule(), limits = RiskLimits(), …)`.
- `decide(ctx)` is called once per observed market event and returns `nothing`, an `OrderIntent` / `CancelIntent`, or a vector of them. `OrderIntent(side, qty_lots, limit_price_ticks; time_in_force = :gtc, post_only = false, …)`.
- The portfolio must be **fresh** (no prior run, empty audit trail), match the session instrument, use `qty_scale == 1`, and start with cash within `RiskLimits.max_initial_cash_subunits`. A failed run leaves the portfolio unchanged; create a new `PaperPortfolio` per run.
- `RiskLimits` defaults: `max_order_lots = 100`, `max_inventory_lots = 100` (checked against the worst case where every live order fills), `max_initial_cash_subunits = 1_000_000_000`, `max_open_orders = 16`. A rejection mutates only the audit trail.

## Four clocks

For each order the simulator keeps the time the information behind the decision became observable (`info_available_ts_ns`), the decision time, the activation time (`decision + FixedLatency.order_entry_ns`), and each fill time (never before activation). Cancels take effect after `cancel_ns`; fills become visible to `decide` only after `report_ns`. `FixedLatency(order_entry_ns; cancel_ns = order_entry_ns, report_ns = order_entry_ns)`.

**Zero latency is diagnostic only.** If any of `order_entry_ns`, `cancel_ns`, or `report_ns` is zero, `assumptions["latency"]["diagnostic_zero_latency"]` is `true`, `zero_latency_components` names them, and `is_zero_latency_diagnostic(result)` returns `true`. The flag is part of `result_hash`, and such runs must not be reported as evidence. Feed delay is recorded separately under `assumptions["feed"]`.

## What `decide` can see

`DecisionContext` holds only `decision_ts_ns`, `info_sequence`, `info_exchange_ts_ns`, the newest observable `event`, a private copy of the observed `snapshot`, its causal `features` row (or `nothing`), reported inventory and cash, and reported `open_orders`. It has no label, target, or outcome fields, and reading any other property throws. A best-effort scan also refuses a closure or callable struct that captures `MovementTarget` values within 4 nested levels; it does not see globals and is not a sandbox. `ForecastPolicy` wraps a fitted forecast model (see [Research Pipeline](Research-Pipeline.md)) into long/flat IOC orders as a minimal example, not a strategy claim.

## Fill model and fees

`L2QueueApproximation` is explicitly approximate, and its rules are copied into `SimulationResult.assumptions`: marketable orders sweep displayed liquidity within the limit and consumed liquidity is not reused; resting orders join the back of their level (or a seeded position with `queue_position = :random`, never ahead of an earlier simulated order); prints at the order's price advance the queue, and a displayed-size decrease advances it only when the level shrinks below the venue size still ahead; simulated orders at one level are FIFO; prints and quote-throughs fill better-priced queues first; orders activating after the last replayed event expire unfilled; no market impact.

`FeeSchedule` charges one integer fee per fill (positive commission, negative rebate, parts-per-million of notional, commissions rounded up). Declared taker slippage is in the fill price and reported separately; neither is charged twice.

## Portfolio, marks, and reconciliation

`PaperPortfolio` is integer-valued. The default `:long_flat` mode follows the `metabolic-ledger` accounting contract (single instrument, inventory never negative, oversells rejected as `unsupported_short`, truncating cost allocation, full close takes the remaining cost). `:signed` mode is a Julia-only research extension; it is flagged outside the parity subset and `parity_document` refuses to export it. Marks use only the venue mid at or before each step; a one-sided book gives a `:stale` mark and no prior mid gives `:missing` (no equity is invented). `reconciliation_errors` re-derives cash, inventory, fees, unrealized PnL, equity, and drawdown at every step.

`SimulationMetrics` reports decisions, order counts (submitted, accepted, rejected, cancelled, filled, expired), fills (maker/taker), filled and accepted lots, `fill_rate`, turnover, fees, slippage, realized PnL, final inventory, final mark and its status, final unrealized PnL and equity, max drawdown, and stale/missing mark steps.

## metabolic-ledger parity

Vendored `metabolic-ledger.parity.v1` fixtures live in `test/fixtures/metabolic_ledger_parity_v1/` (buy, partial and full close, cancel and non-fill, duplicate fill, instrument mismatch, rebate, reject, short rejected) with `PROVENANCE.json` recording the source commit and SHA-256 of each file; re-vendor, never edit in place. `run_parity_fixture` replays them, and `parity_document` emits a long/flat simulation in the same schema for the Rust harness. `decision_records` and `fill_records` produce JSON-ready records for a later trajectory export, which is not implemented yet.

## Tests

`test/simulation.jl` (testset "Paper simulation (RM-1864)") covers input contracts, the separate clocks, taker and passive fills, partial IOC/GTC remainders, cancel latency, deterministic ordering and hashes, eleven numbered leakage testsets, a randomized price-time FIFO oracle, mutation isolation, zero-latency labelling, per-event reconciliation, single-use portfolios, stale/missing marks, records, and the parity fixtures.

_Added by Wiki Keeper (Grok Bot), 2026-10-21._

## Incremental paper replay

The paper simulator maintains run-local indexes for active and pending orders. Terminal orders leave the traversal queues immediately, and the replay avoids rebuilding its indexes for each event. Use the simulation benchmark and replay fixtures to assess performance and accounting parity. The approximate fill model continues to govern the simulated results.

[src/simulation/Indexes.jl](https://github.com/rmems/DendriteTrader.jl/blob/5ba0138cef92963ccd895b496d68b2d30734afbc/src/simulation/Indexes.jl) | [src/simulation/Simulation.jl](https://github.com/rmems/DendriteTrader.jl/blob/5ba0138cef92963ccd895b496d68b2d30734afbc/src/simulation/Simulation.jl) | [benchmark/simulation.jl](https://github.com/rmems/DendriteTrader.jl/blob/5ba0138cef92963ccd895b496d68b2d30734afbc/benchmark/simulation.jl) | [CHANGELOG.md](https://github.com/rmems/DendriteTrader.jl/blob/5ba0138cef92963ccd895b496d68b2d30734afbc/CHANGELOG.md)
