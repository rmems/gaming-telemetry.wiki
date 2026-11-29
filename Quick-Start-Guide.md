<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Quick Start Guide

On Windows x64, start with the [Windows capture bundle](Windows-Capture-Bundle).

Gaming Telemetry is a high-frequency neuromorphic data collector designed for Spiking Neural Network (SNN) training. It captures high-resolution hardware signals from NVIDIA GPUs and Linux-based CPUs to simulate an artificial "nervous system," mapping compute loads, power spikes, and thermal throttling into Parquet batches for later analysis.

Sources: [README.md:1-16](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L1-L16)

The system is game-agnostic and functions by polling NVIDIA NVML and Linux `hwmon`/`powercap` sensors. It is optimized for high-end workstations (e.g., RTX 5080) and records metrics such as PCIe throughput, fan speeds, VRAM allocation, and CPU package power without requiring game-specific integrations.

Sources: [README.md:8-24](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L8-L24), [src/main.rs:292-322](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L292-L322)

## Setup and Prerequisites

Before running the collector, ensure the environment meets the following requirements:
*   **Operating System**: Linux (developed and tested on Fedora).
*   **Hardware**: NVIDIA GPU with NVML support (RTX 50-series preferred) and a CPU supported by `k10temp` (AMD) or `intel-rapl` drivers.
*   **Build Tools**: Rust toolchain (Cargo) installed.

Sources: [README.md:33-37](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L33-L37), [src/cpu.rs:88-110](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L88-L110)

### Configuration Options

The collector's behavior is primarily managed through environment variables rather than CLI arguments to ensure security and ease of use in automated sessions.

| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `SESSION_LABEL` | Short ASCII identifier for the current capture run (e.g., `kcd2`). | `""` (Empty) |
| `POLL_INTERVAL_MS` | Frequency of hardware polling in milliseconds. | `5` |

| `AGENTOS_GIT_SHA` | Manual override for the Git SHA in telemetry metadata. | Local Git HEAD |

Sources: [README.md:48-56](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L48-L56), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:237-251](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L251)

## Core Architecture and Data Flow

The application operates as a high-frequency loop that buffers samples in memory before flushing them to Parquet files. It employs asynchronous backpressure to ensure disk I/O does not block telemetry collection.

```mermaid
flowchart TD
    Start[Start Application] --> Init[Initialize NVML & CPU Monitors]
    Init --> PollLoop{Polling Loop}
    PollLoop -->|Every 5ms| Collect[Capture GPU & CPU Metrics]
    Collect --> Buffer[Add to GpuSample Buffer]
    Buffer --> Check{Buffer Full?}
    Check -->|No| PollLoop
    Check -->|Yes| Backpressure[Check In-Flight Writes]
    Backpressure --> Spawn[Spawn Async Parquet Write]
    Spawn --> PollLoop
    PollLoop -->|Ctrl+C| Shutdown[Flush Final Batch & Exit]
```
The collector uses a `BUFFER_SIZE` of 2000 samples (~10 seconds at default 5ms intervals) to minimize disk writes.

Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:302-357](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L357)

### Data Structures

The primary data unit is the `GpuSample` struct, which aggregates all captured telemetry points.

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
    memory_total_mb: u64,
    encoder_util_perc: u32,
    decoder_util_perc: u32,
    cpu_tctl_c: f32,
    cpu_ccd1_c: f32,
    cpu_ccd2_c: f32,
    cpu_package_power_w: f32,
}
```
Sources: [src/main.rs:156-175](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L156-L175)

## Telemetry Collection Modules

### GPU Monitoring (NVML)
The collector uses the `nvml-wrapper` crate to interface with the NVIDIA Management Library. It specifically targets the first GPU (index 0) and captures excitatory signals like PCIe floods and inhibitory signals like thermal throttle bitmasks.

Sources: [src/main.rs:149-150](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L149-L150), [src/main.rs:308-321](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L308-L321), [Cargo.toml:30](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml#L30)

### CPU Monitoring (Linux Sysfs)
The `CpuMonitor` module discovers system paths for temperature and energy counters via `/sys/class/hwmon` and `/sys/class/powercap`.

```mermaid
graph TD
    Monitor[CpuMonitor::new] --> K10[Discover k10temp]
    Monitor --> RAPL[Discover RAPL Path]
    K10 --> Tctl[Read temp1_input]
    RAPL --> Energy[Read energy_uj]
    Energy --> Calc[Calculate Watts via Time-Delta]
```
Sources: [src/cpu.rs:18-35](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L18-L35), [src/cpu.rs:88-112](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L88-L112)

*   **Temperature**: Reads `temp1_input` (Tctl), `temp3_input` (CCD1), and `temp4_input` (CCD2).
*   **Power**: Discovers energy counters at `/sys/class/powercap/amd-energy:0/energy_uj` or Intel equivalents and calculates wattage based on the microjoule delta between polls.

Sources: [src/cpu.rs:45-66](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L45-L66), [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)

## Running a Session

To capture data, create a dedicated session directory and run the binary with a `SESSION_LABEL`.

```bash
TS=$(date +%Y%m%d_%H%M%S)
SESSION_DIR="neuromorphic_data/kcd2_${TS}"
mkdir -p "$SESSION_DIR" && cd "$SESSION_DIR"
SESSION_LABEL=kcd2 cargo run --release --bin gaming-telemetry
```
Sources: [README.md:41-47](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L41-L47)

### Privacy and Redaction
The application includes a privacy module (`src/privacy.rs`) that automatically redacts absolute home paths in error logs and telemetry metadata, replacing the user's home directory path with the literal string `$HOME`.

Sources: [src/privacy.rs:8-25](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L8-L25)

## Data Export

Once data is captured in Parquet format, it can be exported to the canonical 6-column CSV (the five measurement columns plus `session_label` last) for use in downstream tools like `corinth-canal`.

```bash
cargo run --bin export_csv -- "$SESSION_DIR/gpu_telemetry_v2_batch_1.parquet" canonical.csv
```
The CSV header includes: `timestamp_ms`, `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c`, and `cpu_package_power_w`.

Sources: [README.md:65-72](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L65-L72)

## Summary
Gaming Telemetry provides a streamlined, game-agnostic pipeline for capturing high-frequency hardware signals. By utilizing Rust's asynchronous task management and Polars for efficient Parquet storage, it ensures low-overhead data collection suitable for training complex neural models on real-world gaming workloads.

Sources: [README.md:8-19](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L8-L19), [src/main.rs:302-362](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L362)

### Operator Checklist & Games

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)

</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
