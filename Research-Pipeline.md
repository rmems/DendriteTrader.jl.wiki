# Research Pipeline

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

The research layer turns replayed `BookSnapshot`s into causal features, labels, and chronological splits, then runs baseline forecast models and a spike encoder on them. It lives in four submodules, all re-exported from `DendriteTrader`:

| Submodule | Path | Exports |
|-----------|------|---------|
| `Features` | `src/features/` | `FeatureRow`, `FeatureFrame`, `microstructure_features`, `RollingZScore`, `fit!`, `transform!`, `normalization_parameters`, `MovementLabel` (`Down`/`Flat`/`Up`), `MovementTarget`, `label_event_horizon` |
| `Experiments` | `src/experiments/` | `ChronologicalSplit`, `walk_forward_splits` |
| `Models` | `src/models/` | `ForecastHorizon`, `Forecast`, `AbstractForecastModel`, `predict!`, `reset_state!`, `StationaryModel`, `ImbalanceRule`, `RidgeClassifier` |
| `Spikes` | `src/spikes/` | `AbstractSpikeEncoder`, `SpikeFrame`, `DeltaEncoder`, `encode!`, `spike_density` |

See the second flowchart in [Architecture](Architecture.md) for how they connect. Snapshots come from [Market Replay](Market-Replay.md).

## Causal Features

```julia
microstructure_features(snapshots; allow_sequence_gaps=false) -> FeatureFrame
```

Emits one `FeatureRow` per snapshot that has both a bid and an ask. Each row uses only the current snapshot and the previous complete one:

| Field | Definition |
|-------|------------|
| `exchange_ts_ns`, `sequence` | From the snapshot |
| `spread_ticks` | `ask − bid` |
| `mid_ticks` | `(bid + ask) / 2` |
| `microprice_ticks` | `(ask × bid_size + bid × ask_size) / (bid_size + ask_size)` |
| `imbalance` | `(bid_size − ask_size) / (bid_size + ask_size)` |
| `signed_order_flow` | Top-of-book order-flow change vs. the previous complete snapshot (bid flow − ask flow); `0` for the first row |

Arithmetic is done in `Int128` or exact rationals before converting to `Float64`. Input checks: one venue and instrument, positive clocks, receive ≥ exchange, non-decreasing timestamps, strictly increasing sequences, unique price levels, positive top prices and sizes, and no crossed book. Sequences must also be contiguous unless `allow_sequence_gaps=true`, because order flow needs adjacent exchange events.

`FeatureFrame` is an `AbstractVector{FeatureRow}` that stores rows as a tuple. It rejects out-of-order rows, and the only property you can set is `rows`, which is re-validated.

## Normalization

```julia
z = RollingZScore()
fit!(z, training_frame)          # population mean and std per feature, from training rows only
transform!(z, frame)             # in place; never updates fitted parameters
normalization_parameters(z)      # Dict: feature_names, means, scales, fitted_through_sequence
```

Fitting is done in 256-bit `BigFloat`, so the result does not depend on ambient precision. A zero-variance or all-zero feature gets scale `1.0`. `transform!` throws if the normalizer has not been fitted. The feature order is `spread_ticks, mid_ticks, microprice_ticks, imbalance, signed_order_flow`.

## Labels

```julia
label_event_horizon(snapshots; horizon_events, threshold_ticks=0,
                    allow_sequence_gaps=false) -> Vector{MovementTarget}
```

Compares each anchor snapshot with the snapshot exactly `horizon_events` later in the same vector. The label is `Up` / `Down` when the mid-price move is strictly beyond `±threshold_ticks`, and `Flat` otherwise. Anchors or targets missing a side are skipped rather than compressing time. Trailing anchors without a target are dropped. `horizon_events` must be positive and shorter than the session.

`MovementTarget(anchor_sequence, target_sequence, horizon_events, label)` records both sequences so labels align with features unambiguously.

## Chronological Splits

```julia
walk_forward_splits(n; train_size, validation_size, test_size, embargo, max_horizon)
    -> Vector{ChronologicalSplit}
```

Builds expanding-window splits over indices `1:n`. Each split has `train = 1:train_end`, then `embargo` skipped indices, then `validation`, then `embargo`, then `test`. The next split's training window extends to the previous `test_end`. It throws if `embargo < max_horizon` or if not even one complete split fits. `ChronologicalSplit` checks that ranges are non-empty, ordered, and separated by exactly `embargo`.

**Known gap:** `embargo` and `max_horizon` are counted in rows, not event sequences, so when several rows share one exchange event an event-denominated horizon under-embargoes. `test/leakage_splits_labels.jl` pins this with `@test_broken` assertions (#108, [`5c3f26c`](https://github.com/rmems/DendriteTrader.jl/commit/5c3f26c)); see [Testing](Testing.md).

The function returns index ranges only. Applying them to frames and targets is up to the caller.

## Forecast Models

```julia
ForecastHorizon(events)                      # positive event count
fit!(model, frame::FeatureFrame, targets)    # returns the model
predict!(model, frame, horizon) -> Vector{Forecast}
reset_state!(model)                          # no-op for these stateless baselines
```

`Forecast` holds `horizon`, `exchange_ts_ns`, `sequence`, `classes == (Down, Flat, Up)`, and `probabilities` (finite, non-negative, sum to 1). The docstring states these are class probabilities, not a calibrated win probability for position sizing.

Shared training rules: targets must share one horizon, have unique anchors, and have `target_sequence > anchor_sequence`. Only targets whose `target_sequence` is at or before the last row of the training frame are used (no look-ahead). `predict!` throws before `fit!` or when the horizon differs from the fitted one.

| Model | Behavior |
|-------|----------|
| `StationaryModel()` | Predicts the training class frequencies for every row |
| `ImbalanceRule(threshold=0.0)` | One-hot: `Up` if `imbalance > threshold`, `Down` if `< −threshold`, else `Flat` |
| `RidgeClassifier(ridge=1.0)` | One-vs-class ridge regression on the five features (max-abs scaled, plus intercept), solved with `LinearAlgebra` and softmaxed. Standardized inputs are clamped to ±1e6 at prediction time |

```julia
rows  = FeatureFrame([FeatureRow(10, 1, 1, 100, 100, -0.2, 0),
                      FeatureRow(20, 2, 1, 101, 101, 0.3, 1)])
model = fit!(StationaryModel(), rows, [MovementTarget(1, 2, 1, Up)])
forecast = only(predict!(model, FeatureFrame([rows[1]]), ForecastHorizon(1)))
```

## Spike Encoding

```julia
enc    = DeltaEncoder(; scale=1.0, threshold=1.0, saturation=1)   # saturation in 1:127
frame  = encode!(enc, feature_frame) -> SpikeFrame
spike_density(frame)                                             # share of non-zero cells
reset_state!(enc)                                                # forget the previous row
```

For each of the five feature channels, `DeltaEncoder` computes `(current − previous) × scale`. Magnitudes below `threshold` emit 0. Otherwise it emits `max(1, floor(magnitude))` capped at `saturation`, with the sign of the delta. The first row after construction or `reset_state!` is silent. State carries across `encode!` calls, and sequences and timestamps must keep increasing across calls.

`SpikeFrame` holds `exchange_ts_ns`, `sequence`, and an `Int8` matrix (rows = timestamps, columns = channels).

Example from `test/spikes.jl` (`scale=1, threshold=1, saturation=4`): rows `(0,0,0,0,0)`, `(2,−3,0.2,0,10)`, `(20,−20,0.2,0,10)` encode to `[0 0 0 0 0; 2 −3 0 0 4; 4 −4 0 0 0]`, with density `5/15`.

## Not in the Code Yet

`docs/src/experiments.md` and `docs/superpowers/plans/2026-09-20-snn-hft-experiments.md` also describe calibration, LIF networks, and evidence artifacts. None of these exist in `src/` at `5553736`. The policy and paper-simulator stages did land in #106 (plan Task 5); see [Paper Simulation](Paper-Simulation.md).
