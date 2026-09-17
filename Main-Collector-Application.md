<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Main Collector Application

> The shared `gaming_telemetry` **library crate** (`src/lib.rs`) now hosts the manifest, timing, session, privacy, export, and CPU modules. The collector binary and all helper binaries (`export_csv`, `query`) use that one tested implementation instead of the old `#[path]` include trick, which duplicated a module into every binary that wanted it.


The Main Collector Application is a high-frequency telemetry gathering tool written in Rust, designed to capture GPU and CPU performance metrics for neuromorphic and Spiking Neural Network (SNN) training. It is game-agnostic, focusing on hardware signals that simulate an artificial "nervous system," such as excitatory signals (power/clock spikes) and inhibitory signals (thermal throttling).

Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [src/main.rs:252-255](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L255)

The application orchestrates data collection from NVIDIA GPUs via the NVML library and Linux CPU sensors via `hwmon` and `powercap`. It buffers this data in memory and asynchronously writes it to disk in Parquet format, ensuring minimal impact on the host system's performance during high-intensity gaming sessions.

Sources: [README.md:5-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L10), [src/main.rs:136-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L138)

## System Architecture

The application follows a reactive, loop-based architecture using the `tokio` runtime. It initializes hardware handles, sets up a periodic polling interval, and utilizes an asynchronous write pipeline to handle data persistence.

### Telemetry Pipeline Flow
The following diagram illustrates the data flow from hardware sensors to the final Parquet storage.

```mermaid
flowchart TD
    A[Hardware Sensors] --> B[NVML / Linux hwmon]
    B --> C{Main Polling Loop}
    C --> D[GpuSample Struct]
    D --> E[In-Memory Buffer]
    E -- Buffer Full --> F[Asynchronous Parquet Writer]
    F --> G[(Parquet Batch Files)]
    C -- Ctrl+C --> H[Graceful Shutdown]
    H --> F
```
Sources: [src/main.rs:260-318](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L318), [src/main.rs:163-176](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L163-L176)

## Core Components

### 1. GPU Telemetry (NVML)
The application leverages the `nvml-wrapper` to interface with NVIDIA drivers. It captures a wide array of metrics, including power usage, temperatures, clock speeds, and PCIe throughput.

Key metrics captured:
- **Excitatory**: PCIe Rx/Tx, power spikes, VRAM jumps.
- **Inhibitory**: Thermal and power throttle bitmasks.
- **State**: Fan speed and absolute VRAM usage.

Sources: [README.md:10-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L10-L15), [src/main.rs:271-285](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L285)

### 2. CPU Telemetry (CpuMonitor)
The `CpuMonitor` module tracks CPU performance using Linux-specific interfaces. It calculates package power using a time-delta approach based on energy counters and reads temperatures from `k10temp` (hwmon).

| Feature | Source Interface | Description |
| :--- | :--- | :--- |
| **Tctl Temp** | `/sys/class/hwmon/hwmon*/temp1_input` | Package temperature sensor. |
| **CCD Temps** | `/sys/class/hwmon/hwmon*/temp3_4_input` | Core Complex Die temperatures. |
| **Package Power** | `/sys/class/powercap/*/energy_uj` | Calculated via delta of microjoule energy counters. |

Sources: [src/cpu.rs:10-45](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L10-L45), [src/cpu.rs:88-112](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L88-L112)

### 3. Data Storage Strategy
Telemetry is stored as `GpuSample` objects in a vector buffer. When the buffer reaches `BUFFER_SIZE` (default 2000 samples), it is swapped out and sent to a background task for Parquet serialization using the `polars` library.

```rust
const BUFFER_SIZE: usize = 2000; 
const MAX_IN_FLIGHT_WRITES: usize = 2;
```
To prevent disk I/O from blocking the collection loop, the application caps the number of concurrent "in-flight" writes. If the disk is too slow, backpressure is applied by waiting for a previous write to complete before proceeding.

Sources: [src/main.rs:136-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L138), [src/main.rs:211-225](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L211-L225)

## Configuration and Environment

The collector is configured primarily through environment variables to maintain its game-agnostic nature.

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `SESSION_LABEL` | String | N/A | Identifier for the current run (e.g., `kcd2`, `cp2077`). |
| `POLL_INTERVAL_MS` | Integer | 5 | Time between telemetry samples in milliseconds. |

| `AGENTOS_GIT_SHA` | String | "unknown" | Used for versioning telemetry batches. |

Sources: [src/main.rs:114-118](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L114-L118), [src/main.rs:260-265](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L265), [README.md:38-42](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L38-L42)

## Privacy and Safety

The application includes a `privacy` module to ensure that personal information, specifically local system paths, is redacted before being sent to logs or error reporting services.

- **Path Redaction**: Replaces occurrences of the user's `$HOME` directory with the literal string `$HOME`.
- **System Isolation**: The collector specifically avoids walking the filesystem, Steam libraries, or Proton prefixes to maintain user privacy.

Sources: [src/privacy.rs:1-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L25), [README.md:92-94](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L92-L94)

## Data Model (GpuSample)

The `GpuSample` struct represents a single point in time for the hardware state.

```rust
struct GpuSample {
    timestamp: DateTime<Utc>,
    session_label: String,
    power_usage_mw: u32,
    temperature_c: u32,
    graphics_clock_mhz: u32,
    memory_clock_mhz: u32,
    pcie_rx_throughput_kbps: u32,
    pcie_tx_throughput_kbps: u32,
    pstate: u32,
    throttle_reasons: u64,
    fan_speed_perc: u32,
    memory_used_mb: u64,
    cpu_tctl_c: f32,
    cpu_package_power_w: f32,
}
```
Sources: [src/main.rs:114-134](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L114-L134)

## Graceful Shutdown
The application listens for `SIGINT` (Ctrl+C). Upon receiving the signal, it:
1. Flushes the current in-memory buffer to a final Parquet batch.
2. Awaits all "in-flight" asynchronous writes to complete.
3. Reports any write failures that occurred during the session.

Sources: [src/main.rs:232-250](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L232-L250), [src/main.rs:341-352](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L341-L352)

## Summary
The Main Collector Application serves as a high-performance data acquisition engine for gaming hardware telemetry. By utilizing asynchronous Rust, NVML, and Linux energy counters, it provides the high-fidelity data necessary for training neuromorphic models while ensuring system stability and user privacy through a non-intrusive, game-agnostic design.

### Export CSV Utility

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
