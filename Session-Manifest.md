# Session Manifest and Timing Quality

The session directory is self-describing. The collector writes a versioned `session_manifest.json` sidecar at session start and finalizes it on clean shutdown with the end timestamp and a timing-quality summary — so anything replaying the data (neuromorphic training pipelines, `corinth-canal`) can tell *how well* the requested cadence actually held.

The manifest deliberately records nothing personal: no usernames, home paths, Steam identifiers, secrets, or wider machine inventory. Hardware identity is model names only (`HostInfo.gpu_name`, `driver`, `cpu_model`).

## Lifecycle

- **Start**: the manifest is written when the session starts, so it exists during capture.
- **Finalize**: on clean shutdown the end timestamp (`ended_at_utc`) and the `TimingSummary` are recorded.
- **Restart**: an exclusive advisory session lock (`.gaming-telemetry.lock` in the session dir) is acquired so a second collector cannot race the manifest and the batch-number scan. A restarting process bumps `restart_count` (and `unclean_restart_count` when the previous process never finalized), and preserves the earlier process's metadata in `prior_runs` — the session-level identity fields (`session_id`, `started_at_utc`) stay stable.

## Stale Temporary Reclamation

Atomic writes go through a temporary (`session_manifest.json.<pid>.<nanos>.<sequence>.tmp`, all three numeric) then `rename`. In-process failures clean up after themselves, but a `SIGKILL` (or power loss) between `create_new` and `rename` strands the temporary permanently. At startup the collector sweeps stranded temporaries, under the exclusive session lock, so it can only ever claim files no live writer owns. Only the exact shape it generates is matched — an operator's `session_manifest.json.backup.tmp` is deliberately spared, and a temporary that cannot be deleted is reported rather than dropped.

## Manifest Fields

| Field | Type | Notes |
| :--- | :--- | :--- |
| `schema_version` | `u32` | Currently **1**; bumped only on a breaking change to the field layout |
| `session_id`, `session_label` | `String` | Stable session identity |
| `started_at_utc` / `run_started_at_utc` | `DateTime<Utc>` | Session identity timestamp / this process's start |
| `ended_at_utc` | `DateTime<Utc>` | Set on clean shutdown |
| `poll_interval_ms_requested` | `u64` | Requested cadence |
| `collector_version` | `String` | From Cargo (`CARGO_PKG_VERSION`) |
| `git_commit` | `String` | Short SHA: `AGENTOS_GIT_SHA` → build.rs-embedded SHA → `"unknown"` |
| `restart_count` / `unclean_restart_count` | `u32` | Restarts; restarts where the prior process never finalized |
| `host` | `HostInfo` | GPU/driver/CPU model names only |
| `workload` | `Workload` | `class` (from `WORKLOAD_CLASS`, default `"gaming"`) + label |
| `parquet_write_failures` | `u32` | Failed batch writes; nonzero means `timing.sample_count` can exceed rows on disk |
| `timing` | `TimingSummary` | See below |
| `prior_runs` | `Vec<PriorRun>` | One entry per earlier collector process in this session |

## Timing Quality (`TimingSummary`)

A nominal 5 ms stream does not necessarily behave like a 5 ms stream. The collector measures the observed interval between samples on a **monotonic** clock (`Instant`), while row timestamps come from the wall clock (`Utc::now()`); the summary records which basis is which, because an NTP step moves row timestamps but not the measured intervals.

- **Percentiles**: `p50` / `p95` / `max` of the observed inter-sample interval, in ms (100 µs histogram buckets to 100 ms, millisecond buckets to 10 s, exponential overflow bins beyond — fixed memory regardless of capture length).
- **`late_sample_count`**: samples whose interval exceeded the requested interval by more than 1.5× (loose enough not to flag ordinary scheduler jitter).
- **`skipped_tick_estimate`**: estimated dropped ticks.
- **`sample_count`**: samples observed by this process.
- **`scope`**: timing values describe only the latest collector process after a restart.
- **`elapsed_basis`**: `"monotonic"`; **`row_timestamp_basis`**: `"wall-clock"`.

Sources: `src/manifest.rs`, `src/timing.rs`, `src/session.rs`, `src/build_info.rs` in [rmems/gaming-telemetry](https://github.com/rmems/gaming-telemetry).
