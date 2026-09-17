<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# NVML GPU Sensor Polling (Part 2)

## Introduction

NVML GPU Sensor Polling is a core feature of the Gaming Telemetry project designed to capture high-frequency hardware metrics for neuromorphic and Spiking Neural Network (SNN) training. The system interfaces with the NVIDIA Management Library (NVML) to collect granular data on GPU state—such as power usage, clock speeds, and thermal throttling—mapping these hardware signals to concepts like "excitatory" or "inhibitory" inputs for AI models.

Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [src/main.rs:252-254](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L254)

The polling system is implemented in Rust and runs as an asynchronous task, sampling hardware every 5 milliseconds by default. It is engineered to be game-agnostic, focusing solely on hardware telemetry without interacting with game files or overlays, and writes captured data into Parquet batches for efficient storage and later analysis.

Sources: [README.md:15-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L15-L18), [src/main.rs:256-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L256-L261)

## System Architecture

The architecture relies on a central polling loop managed by the Tokio runtime. It coordinates data acquisition from the GPU (via NVML) and the CPU (via Linux sysfs), buffers the results, and flushes them to disk using a non-blocking background task.

### Data Acquisition Flow

The primary loop uses `tokio::select!` to handle interval ticks and shutdown signals. Each tick triggers a synchronous poll of the hardware sensors.

```mermaid
flowchart TD
    A[Timer Tick] --> B[Poll NVML GPU]
    B --> C[Poll CPU Monitor]
    C --> D[Create GpuSample]
    D --> E{Buffer Full?}
    E -- No --> A
    E -- Yes --> F[Spawn Parquet Write]
    F --> G[Clear Buffer]
    G --> A
    H[Ctrl+C Signal] --> I[Perform Shutdown]
    I --> J[Flush Remaining Buffer]
    J --> K[Wait for In-flight Writes]
```
This diagram illustrates the high-frequency sampling loop and the asynchronous hand-off for data persistence.
Sources: [src/main.rs:269-323](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L269-L323)

### Sensor Integration Components

The system integrates multiple hardware interfaces to provide a comprehensive telemetry profile.

| Component | Source | Metrics Collected |
| :--- | :--- | :--- |
| **GPU (NVML)** | `nvml-wrapper` | Power (mW), Temp (C), Clocks (MHz), PCIe throughput, Throttle reasons, VRAM usage, Encoder/Decoder utilization. |
| **CPU (k10temp)** | `/sys/class/hwmon` | Tctl temperature, CCD1/CCD2 temperatures. |
| **CPU (Powercap)** | `/sys/class/powercap` | RAPL energy counters used to calculate Package Power (W) via time-delta. |

Sources: [src/main.rs:100-116](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L100-L116), [src/cpu.rs:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L1-L12), [src/cpu.rs:101-128](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L101-L128)

## Data Management and Storage

### The GpuSample Structure
Every poll result is stored in a `GpuSample` struct. This structure contains all necessary fields for neuromorphic training, including a `session_label` to identify the specific workload (e.g., `kcd2`, `cp2077`).

Sources: [src/main.rs:100-120](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L100-L120)

### Asynchronous Parquet Writing
To maintain a strict 5ms polling interval without jitter caused by disk I/O, the system uses a batching strategy:
1.  **Buffering**: Samples are collected in a vector with a capacity of 2000 (`BUFFER_SIZE`).
2.  **Backpressure**: The system allows a maximum of 2 `MAX_IN_FLIGHT_WRITES`. If writes are slower than the data generation, the loop will wait for a write to finish before continuing.
3.  **Persistence**: Data is converted into a Polars DataFrame and saved as a Parquet file named `gpu_telemetry_v2_batch_N.parquet`.

Sources: [src/main.rs:118-120](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L120), [src/main.rs:136-173](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L173), [src/main.rs:215-230](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L215-L230)

## Implementation Details

### CPU Power Calculation
Unlike the GPU which provides instantaneous power via NVML, CPU power is derived from energy counters. The `CpuMonitor` tracks the delta in microjoules (`uj`) over the elapsed time between polls to calculate wattage.

```mermaid
sequenceDiagram
    participant M as Main Loop
    participant C as CpuMonitor
    participant S as /sys/class/powercap
    M->>C: poll()
    C->>S: Read current_energy_uj
    Note over C: delta = current - last_energy
    Note over C: power = delta / elapsed_time
    C-->>M: return (temp, power_w)
```
Sources: [src/cpu.rs:71-92](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L71-L92)

### Privacy and Path Redaction
Since telemetry logs may contain file paths (e.g., in error messages), the system includes a privacy module. It redacts the user's `$HOME` directory path to prevent personal information from being captured in logs.

Sources: [src/privacy.rs:10-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L10-L25), [src/main.rs:202-205](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L202-L205)

## Configuration

The polling behavior is primarily controlled through environment variables.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SESSION_LABEL` | (Empty) | Label for the current data capture session. |
| `POLL_INTERVAL_MS` | `5` | The frequency at which sensors are polled. |
| `AGENTOS_GIT_SHA` | "unknown" | Git SHA recorded in the session manifest (falls back to the build.rs-embedded SHA, then `unknown`). |

Sources: [src/main.rs:17-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L17-L25), [src/main.rs:88-91](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L88-L91), [src/main.rs:256-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L256-L261)

## Conclusion

The NVML GPU Sensor Polling system provides a high-fidelity telemetry stream by combining direct hardware access with efficient asynchronous processing. By capturing detailed GPU and CPU metrics at sub-10ms intervals, it enables the creation of datasets that accurately reflect the "nervous system" of high-performance compute workloads.

Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [src/main.rs:324-325](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L324-L325)

### CPU Hardware Monitoring

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
