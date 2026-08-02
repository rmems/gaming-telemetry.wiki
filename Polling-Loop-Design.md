<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Polling Loop Design

## Introduction
The polling loop is the core architectural component of the `gaming-telemetry` collector, designed to capture high-frequency GPU and CPU performance metrics. It operates as a high-performance, asynchronous loop using the Tokio runtime to sample hardware states at precise intervals, typically every 5ms. The design prioritizes low latency and minimal overhead to ensure that the monitoring process does not significantly impact the gaming performance of the workstation.

The system is optimized for training Spiking Neural Networks (SNNs) by mapping hardware signals—such as power spikes (excitatory) or thermal throttling (inhibitory)—to a neuromorphic "nervous system." Collected data is buffered in memory and periodically flushed to Parquet files using asynchronous, non-blocking I/O to prevent disk latency from stalling the primary telemetry acquisition loop.

Sources: [README.md:3-13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L13), [src/main.rs:271-285](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L285)

## Core Architecture and Data Flow
The polling loop utilizes a `tokio::select!` block to multiplex between hardware sampling ticks and system signals (such as Ctrl+C for shutdown).

### The Sampling Process
At every interval tick, the loop queries the NVIDIA Management Library (NVML) for GPU metrics and custom Linux sysfs monitors for CPU metrics. These individual metrics are aggregated into a `GpuSample` struct and pushed into an in-memory buffer.

```mermaid
graph TD
    Start([Interval Tick]) --> NVML[Query NVML GPU Metrics]
    NVML --> CPU[Query CPU Monitor]
    CPU --> Struct[Create GpuSample Struct]
    Struct --> Buffer[Push to Vec Buffer]
    Buffer --> Check{Buffer Full?}
    Check -- No --> Start
    Check -- Yes --> Batch[Spawn Async Parquet Write]
    Batch --> Start
```
*The diagram illustrates the sequential hardware sampling and the conditional branching used for batch processing.*

Sources: [src/main.rs:271-331](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L331), [src/cpu.rs:36-40](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L40)

### Key Data Structure: GpuSample
The `GpuSample` struct encapsulates the comprehensive hardware state at a specific point in time.

| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp` | `DateTime<Utc>` | The UTC time the sample was recorded. |
| `power_usage_mw` | `u32` | GPU power usage in milliwatts. |
| `temperature_c` | `u32` | GPU temperature in Celsius. |
| `graphics_clock_mhz` | `u32` | Current GPU graphics clock frequency. |
| `pcie_rx_kbps` | `u32` | PCIe receive throughput. |
| `throttle_reasons` | `u64` | Bitmask of hardware throttling reasons. |
| `cpu_tctl_c` | `f32` | CPU package temperature. |
| `cpu_package_power_w` | `f32` | Calculated CPU package power in Watts. |

Sources: [src/main.rs:113-136](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L113-L136)

## Concurrency and Backpressure
To maintain a high-frequency (5ms) poll rate, the system decouples data acquisition from disk I/O. 

### Asynchronous Batching
When the in-memory buffer reaches its capacity (`BUFFER_SIZE = 2000`), the collector moves the current vector of samples to a background task for Parquet serialization. This is handled by a `JoinSet`, which tracks in-flight writes.

### Backpressure Mechanism
To prevent memory exhaustion if the disk is slow, the loop implements a backpressure mechanism using `MAX_IN_FLIGHT_WRITES = 2`. Before spawning a new write task, the system reclaims finished tasks; if two writes are already in progress, the loop waits (reclaims) until one finishes before proceeding with the next sample.

```mermaid
sequenceDiagram
    participant Loop as Main Polling Loop
    participant Buffer as Memory Buffer
    participant JS as JoinSet (In-Flight)
    participant Disk as Parquet Writer

    Loop->>Buffer: Push Sample
    Note over Loop, Buffer: Buffer size reaches 2000
    Loop->>JS: Check active writes
    alt writes < 2
        Loop->>JS: Spawn Write Task
        JS->>Disk: write_to_parquet()
    else writes >= 2
        Loop->>JS: reclaim_in_flight() (AWAIT)
        JS-->>Loop: Task Complete
        Loop->>JS: Spawn Write Task
    end
```
*Sequence of events during a buffer flush showing the backpressure check against in-flight writes.*

Sources: [src/main.rs:138-140](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L138-L140), [src/main.rs:218-237](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L218-L237), [src/main.rs:333-350](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L333-L350)

## Hardware Monitoring Implementation

### CPU Telemetry Logic
CPU metrics are derived from Linux `hwmon` and `powercap` (RAPL) energy counters. Because RAPL provides cumulative energy usage in microjoules, the `CpuMonitor` calculates real-time wattage by measuring the energy delta between two points in time divided by the elapsed seconds.

```rust
let delta_uj = current_energy - self.last_energy_uj;
let power_w = (delta_uj as f32 / 1_000_000.0) / elapsed_sec;
```
Sources: [src/cpu.rs:14-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L14-L25), [src/cpu.rs:71-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L71-L85)

### GPU Telemetry Logic
GPU metrics are fetched directly from the NVIDIA driver via the `nvml-wrapper` crate. This includes clock speeds, utilization percentages, and encoder/decoder activity.
Sources: [src/main.rs:291-310](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L291-L310)

## Configuration and Control
The behavior of the loop is governed by environment variables and system signals.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `POLL_INTERVAL_MS` | `5` | Milliseconds between telemetry samples. |
| `SESSION_LABEL` | `""` | A string label (e.g., `cp2077`) applied to every row in the dataset. |
| `SENTRY_AUTH_TOKEN` | `None` | If provided, enables error reporting to Sentry. |

Sources: [src/main.rs:276-285](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L276-L285), [src/main.rs:94-111](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L94-L111), [README.md:46-52](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L46-L52)

### Graceful Shutdown
The loop listens for `SIGINT` (Ctrl+C). Upon receiving the signal, the system triggers `perform_shutdown`, which:
1. Flushes any remaining samples in the memory buffer to a final Parquet batch.
2. Awaits all currently in-flight background write tasks.
3. Reports any write failures that occurred during the session.

Sources: [src/main.rs:249-268](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L249-L268), [src/main.rs:352-363](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L352-L363)

## Summary
The Polling Loop Design in `gaming-telemetry` ensures high-fidelity data collection for SNN training by using an asynchronous, buffered, and backpressure-aware architecture. By offloading heavy I/O operations to background tasks and utilizing low-level hardware interfaces, it provides a robust mechanism for capturing the complex dynamics of modern gaming workloads.

### Privacy and Redaction Mechanisms

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
