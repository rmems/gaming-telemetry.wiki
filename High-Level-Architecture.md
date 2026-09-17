<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# High-Level Architecture

The gaming-telemetry system is a high-frequency data collector designed to capture GPU and CPU performance metrics for Spiking Neural Network (SNN) training. The system is game-agnostic and functions as a neuromorphic "nervous system" observer, mapping hardware signals like PCIe throughput, power spikes, and thermal throttling into structured Parquet batches.

The architecture is built on Rust and utilizes a polling-based loop with asynchronous I/O to ensure minimal interference with game performance while maintaining high-fidelity data capture (defaulting to 5ms intervals). It leverages Linux-specific interfaces such as NVIDIA NVML for GPU data and `hwmon`/`powercap` for CPU telemetry.

Sources: [README.md:1-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L15), [src/main.rs:242-260](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L242-L260)

## Core Components and Data Flow

The system architecture consists of a primary telemetry loop that coordinates specialized monitors for GPU and CPU metrics. Data is buffered in-memory and periodically flushed to disk using asynchronous tasks to prevent blocking the main capture thread.

### System Architecture Diagram
The following diagram illustrates the relationship between the telemetry collector, hardware interfaces, and the data output pipeline.

```mermaid
flowchart TD
    subgraph Hardware_Interfaces[Hardware Interfaces]
        NVML[NVIDIA NVML]
        HWMON[Linux hwmon/k10temp]
        RAPL[Powercap/RAPL]
    end

    subgraph Collector_Core[Telemetry Collector]
        MainLoop[Main Polling Loop]
        CpuMon[CpuMonitor]
        Buffer[Sample Buffer]
    end

    subgraph Storage[Output Pipeline]
        AsyncWriter[Async Parquet Writer]
        ParquetFile[(Parquet Batches)]
    end

    MainLoop -->|Poll| NVML
    MainLoop -->|Invoke| CpuMon
    CpuMon -->|Read| HWMON
    CpuMon -->|Read| RAPL
    MainLoop -->|Push Sample| Buffer
    Buffer -->|Threshold Reached| AsyncWriter
    AsyncWriter -->|Write| ParquetFile
```
Sources: [src/main.rs:270-320](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L270-L320), [src/cpu.rs:18-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L18-L35)

## Telemetry Collection

### GPU Monitoring
GPU data is retrieved using the `nvml-wrapper` crate, targeting the primary GPU (index 0). The collector captures power usage, temperatures, clock speeds, PCIe throughput, and memory utilization. It also monitors performance states (PState) and specific throttle reason bitmasks, which are categorized as "inhibitory" signals for neuromorphic training.
Sources: [src/main.rs:272-288](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L272-L288), [README.md:9-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L9-L12)

### CPU Monitoring
CPU telemetry is handled by the `CpuMonitor` struct. It discovers hardware paths in `/sys/class/hwmon` for temperatures and `/sys/class/powercap` for energy counters.
- **Temperatures**: Reads `Tctl` (package), `CCD1`, and `CCD2` temperatures from `k10temp`.
- **Power**: Calculates package power (Watts) using a time-delta calculation based on `energy_uj` counters from Running Average Power Limit (RAPL).

```rust
pub fn poll(&mut self) -> (f32, f32) {
    let tctl_c = self.read_tctl();
    let power_w = self.read_power_delta();
    (tctl_c, power_w)
}
```
Sources: [src/cpu.rs:38-42](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L38-L42), [src/cpu.rs:74-94](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L74-L94)

## Data Management and Persistence

The system uses a `GpuSample` struct to store unified metrics. Samples are collected into a vector until the `BUFFER_SIZE` (default 2000) is reached, at which point the buffer is moved to an asynchronous task for Parquet serialization.

### Data Schema Table
| Field | Type | Description | Source |
| :--- | :--- | :--- | :--- |
| `timestamp_ms` | `i64` | UTC milliseconds since epoch | [src/main.rs:136](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136) |
| `session_label` | `String` | Sanitized label for the capture run | [src/main.rs:138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L138) |
| `power_usage_mw` | `u32` | GPU power usage in milliwatts | [src/main.rs:139](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L139) |
| `throttle_reasons_bitmask`| `u64` | Bitmask of GPU performance limiters | [src/main.rs:146](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L146) |
| `cpu_package_power_w` | `f32` | Calculated CPU package power in Watts | [src/main.rs:155](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L155) |

### Write Concurrency and Backpressure
To prevent unbounded memory growth during slow disk I/O, the system implements a backpressure mechanism using `JoinSet` and `MAX_IN_FLIGHT_WRITES` (capped at 2). Before spawning a new write task, the system checks for and reclaims completed tasks.
Sources: [src/main.rs:107-109](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L107-L109), [src/main.rs:207-223](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L207-L223)

## Safety and Privacy
The system includes utilities to redact sensitive user information from logs and error reports. Specifically, the `privacy` module identifies the user's `$HOME` directory and replaces it with the literal string `"$HOME"` in any captured strings, such as file paths in error messages.
Sources: [src/privacy.rs:10-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L10-L25)

## Error Handling and Integration
The project uses `anyhow` for error management. Crash reporting goes to stderr with path redaction; Sentry was removed. Build identity (Git SHA) is still resolved — via `AGENTOS_GIT_SHA`, the build.rs-embedded SHA, or `unknown` — and recorded in the session manifest instead.
Sources: [src/main.rs:52-90](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L52-L90), [Cargo.toml:19-19](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L19)

## Conclusion
The high-level architecture of `gaming-telemetry` provides a robust, low-latency pipeline for hardware observability. By separating hardware polling from asynchronous storage operations and enforcing strict backpressure, the system ensures reliable data collection suitable for training complex neuromorphic models without impacting the host workstation's gaming performance. 
Sources: [README.md:1-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L25), [src/main.rs:242-340](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L242-L340)

### Neuromorphic Concept Mapping

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
