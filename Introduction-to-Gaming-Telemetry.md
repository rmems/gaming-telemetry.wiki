<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Introduction to Gaming Telemetry

Gaming Telemetry is a high-frequency data collection system designed to capture GPU and CPU performance metrics from Linux workstations. It is specifically optimized for NVIDIA RTX 50-series GPUs and is intended to produce datasets for training Spiking Neural Networks (SNN) and neuromorphic models. The collector operates in a game-agnostic manner by interfacing directly with hardware sensors via NVIDIA Management Library (NVML) and Linux `hwmon`/`powercap` interfaces.

The system maps hardware signals to an artificial "nervous system," categorizing metrics as excitatory (spikes in power/clock), inhibitory (throttling bitmasks), or state/momentum (VRAM usage and fan speeds). Captured data is buffered and written to Parquet files in batches, which can then be exported to canonical formats for replay and training.
Sources: [README.md:3-13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L13), [src/main.rs:172-176](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L176)

## System Architecture

The architecture is built on an asynchronous Rust runtime using `tokio`, featuring a main telemetry loop that polls hardware at a default interval of 5ms. The system is composed of several key modules: `main.rs` for the primary orchestration, `cpu.rs` for processor-specific metrics, and `privacy.rs` for data sanitization.

### Data Collection Flow
The following diagram illustrates the lifecycle of a telemetry sample from hardware polling to persistent storage.

```mermaid
flowchart TD
    Start([Start Collector]) --> InitNVML[Initialize NVML]
    InitNVML --> InitCPU[Initialize CpuMonitor]
    InitCPU --> Loop{Poll Interval}
    Loop --> PollGPU[Read NVML: Power, Temp, Clocks]
    Loop --> PollCPU[Read hwmon/RAPL: Tctl, Watts]
    PollGPU --> CreateSample[Construct GpuSample]
    PollCPU --> CreateSample
    CreateSample --> Buffer{Buffer Full?}
    Buffer -- No --> Loop
    Buffer -- Yes --> AsyncWrite[Spawn Parquet Write Task]
    AsyncWrite --> Loop
    Loop -- Ctrl+C --> Shutdown[Flush Buffer & Drain Tasks]
    Shutdown --> End([Exit])
```
Sources: [src/main.rs:245-316](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L245-L316), [src/cpu.rs:26-34](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L26-L34)

### Telemetry Modules

| Component | Responsibility | Source Files |
| :--- | :--- | :--- |
| **GPU Collector** | Interfaces with `nvml-wrapper` to fetch power, thermals, clocks, and PCIe throughput. | `src/main.rs` |
| **CPU Monitor** | Discovers and reads `k10temp` and `RAPL` paths to calculate Tctl temperature and package power. | `src/cpu.rs` |
| **Privacy Redactor** | Ensures absolute paths in logs/errors are replaced with `$HOME`. | `src/privacy.rs` |
| **Persistence** | Uses `polars` to write buffered samples into Parquet batches. | `src/main.rs` |

## Data Model and Storage

Telemetry is stored in a structured format within `GpuSample` objects. These samples are collected into buffers of 2000 records (approximately 10 seconds of data) before being written to disk.
Sources: [src/main.rs:136-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L138)

### Captured Metrics Schema
The collector records a comprehensive set of metrics described in the table below:

| Field | Type | Description | Source |
| :--- | :--- | :--- | :--- |
| `timestamp_ms` | `i64` | UTC timestamp in milliseconds | [src/main.rs:141](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L141) |
| `session_label` | `String` | Labeled identifier for the capture session | [src/main.rs:142](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L142) |
| `power_usage_mw` | `u32` | GPU power consumption in milliwatts | [src/main.rs:143](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L143) |
| `temperature_c` | `u32` | GPU core temperature in Celsius | [src/main.rs:144](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L144) |
| `graphics_clock_mhz`| `u32` | Current GPU graphics clock frequency | [src/main.rs:145](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L145) |
| `pcie_rx_kbps` | `u32` | PCIe receive throughput | [src/main.rs:147](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L147) |
| `cpu_tctl_c` | `f32` | CPU package temperature (Tctl) | [src/main.rs:156](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L156) |
| `cpu_package_power_w`| `f32` | Calculated CPU package power in Watts | [src/main.rs:159](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L159) |

### Storage Format
Output files are named following the pattern `gpu_telemetry_v2_batch_N.parquet`. The system implements backpressure by limiting the number of `MAX_IN_FLIGHT_WRITES` to 2, ensuring that slow disk I/O does not lead to unbounded memory growth.
Sources: [src/main.rs:139-140](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L139-L140), [src/main.rs:188-190](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L188-L190)

## Hardware Interfacing

### CPU Telemetry Logic
The `CpuMonitor` class handles the discovery of Linux system paths to gather processor data. It uses time-delta calculations to determine power consumption from energy counters.

```mermaid
classDiagram
    class CpuMonitor {
        -last_energy_uj: u64
        -last_time: Instant
        -k10temp_base_path: Option~PathBuf~
        -rapl_path: Option~PathBuf~
        +new() CpuMonitor
        +poll() (f32, f32)
        -read_tctl() f32
        -read_power_delta() f32
        -discover_k10temp_path() Option~PathBuf~
        -discover_rapl_path() Option~PathBuf~
    }
```
Sources: [src/cpu.rs:12-24](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L12-L24)

*   **Discovery**: The system searches `/sys/class/hwmon` for the `k10temp` driver and scans multiple `/sys/class/powercap` paths for RAPL (Running Average Power Limit) energy counters. Sources: [src/cpu.rs:88-115](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L88-L115)
*   **Power Calculation**: Power is calculated as the change in energy (`delta_uj`) divided by the elapsed time between polls. Sources: [src/cpu.rs:69-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L69-L85)

### Privacy and Security
The system includes utilities to redact personal information from error logs. Specifically, the `redact_personal_path` function replaces occurrences of the user's `$HOME` directory with the literal string `"$HOME"`. The collector is designed to be non-intrusive, explicitly avoiding walking Steam libraries or Proton prefixes.
Sources: [src/privacy.rs:8-30](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L8-L30), [README.md:94-96](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L94-L96)

## Configuration and Usage

The collector's behavior is primarily driven by environment variables:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `SESSION_LABEL` | Identifier used for labeling all rows in a session. | Required |
| `POLL_INTERVAL_MS` | The frequency of telemetry polling in milliseconds. | `5` |
| `WORKLOAD_CLASS` | Workload classification recorded in the session manifest. | Defaults to `gaming` |

Sources: [src/main.rs:128-130](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L128-L130), [src/main.rs:253-257](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L253-L257), [src/main.rs:59-63](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L59-L63)

### Graceful Shutdown
The application handles `SIGINT` (Ctrl+C). Upon receiving the signal, it triggers `perform_shutdown`, which flushes the remaining buffered samples to a final Parquet batch and waits for all in-flight asynchronous write tasks to complete before exiting.
Sources: [src/main.rs:228-241](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L228-L241), [src/main.rs:322-331](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L322-L331)

## Conclusion
Gaming Telemetry provides a high-fidelity pipeline for hardware monitoring on Linux. By combining NVML and kernel-level sensor data, it creates a robust dataset suitable for neuromorphic training, while maintaining a lean, game-agnostic profile and ensuring data privacy through automated path redaction.

### Prerequisites & System Requirements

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
