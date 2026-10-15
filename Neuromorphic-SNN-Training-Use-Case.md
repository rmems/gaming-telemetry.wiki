<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Neuromorphic SNN Training Use Case

## Introduction

The Neuromorphic Spiking Neural Network (SNN) Training Use Case focuses on capturing high-frequency hardware telemetry to provide training data for models that simulate an artificial "nervous system." By monitoring GPU and CPU signals, the system records how compute loads affect hardware state, mapping these signals to excitatory and inhibitory inputs for SNNs. This allows models to learn the relationship between game-agnostic workloads and hardware responses like power spikes, thermal throttling, and PCIe throughput.

Sources: [README.md:1-16](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L1-L16), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

The system is optimized for high-performance workstations (e.g., RTX 5080) and operates by polling NVIDIA NVML and Linux CPU sensors at millisecond intervals. Data is processed into Parquet batches, which can then be exported to a canonical CSV format for replay in neuromorphic training environments like `corinth-canal`.

Sources: [README.md:3-19](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L3-L19), [README.md:77-85](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L77-L85)

## System Architecture and Data Flow

The architecture is built around a high-frequency polling loop that aggregates data from disparate hardware sensors into a unified `GpuSample` structure. The data flow follows a pipeline from raw hardware registers to persistent Parquet storage.

### Data Acquisition Pipeline

Telemetry is gathered from two primary sources:
1.  **NVIDIA NVML**: Provides detailed GPU metrics including power, temperature, clocks, and PCIe throughput.
2.  **Linux Sysfs**: The `CpuMonitor` module discovers paths in `/sys/class/hwmon` (for k10temp) and `/sys/class/powercap` (for RAPL) to track CPU thermal and energy data.

Sources: [src/main.rs:294-332](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L294-L332), [src/cpu.rs:65-103](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L65-L103)

```mermaid
flowchart TD
    subgraph Hardware_Sensors
        NVML[NVIDIA NVML API]
        HWMON[/sys/class/hwmon/k10temp/]
        RAPL[/sys/class/powercap/energy_uj/]
    end

    subgraph Collector_Logic
        MAIN[main.rs Poll Loop]
        CPU[cpu.rs CpuMonitor]
    end

    NVML -- GPU Stats --> MAIN
    HWMON -- Temperature --> CPU
    RAPL -- Energy Delta --> CPU
    CPU -- CPU Stats --> MAIN
    MAIN -- GpuSample Vec --> BUFFER[(In-Memory Buffer)]
    BUFFER -- Batch Threshold --> WRITER[Parquet Writer]
    WRITER --> DISK[(.parquet files)]
```
The diagram shows the flow of telemetry from hardware-specific interfaces through the collector's polling loop into persistent storage.
Sources: [src/main.rs:294-342](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L294-L342), [src/cpu.rs:10-50](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L10-L50)

### Signal Mapping for SNNs

The captured metrics are categorized based on their role in a neuromorphic model:

| Signal Category | Metrics Included | SNN Interpretation |
| :--- | :--- | :--- |
| **Excitatory** | PCIe Rx/Tx, Power Spikes, VRAM jumps | Stimulates neural activity based on workload increases. |
| **Inhibitory** | Thermal/Power Throttling bitmasks | Signals constraints or suppression of activity. |
| **State / Momentum** | Fan Speed, Clock Speeds, VRAM Usage | Provides baseline context for the system's current state. |

Sources: [README.md:11-16](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L11-L16), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Component Logic

### CPU Telemetry Tracking
The `CpuMonitor` class implements a time-delta calculation to derive accurate package power in Watts from cumulative energy counters (RAPL). It automatically discovers the appropriate paths for AMD (k10temp) or Intel platforms.

```rust
// src/cpu.rs:56-72
fn read_power_delta(&mut self) -> f32 {
    let current_energy = self.rapl_path.as_ref().and_then(|p| Self::read_u64_file(p)).unwrap_or(self.last_energy_uj);
    let now = Instant::now();
    let elapsed_sec = now.duration_since(self.last_time).as_secs_f32();

    let power_w = if elapsed_sec > 0.0 && current_energy >= self.last_energy_uj {
        let delta_uj = current_energy - self.last_energy_uj;
        (delta_uj as f32 / 1_000_000.0) / elapsed_sec
    } else { 0.0 };

    self.last_energy_uj = current_energy;
    self.last_time = now;
    power_w.max(0.0)
}
```
Sources: [src/cpu.rs:56-72](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L56-L72), [src/cpu.rs:105-120](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L105-L120)

### Batch Processing and Concurrency
To prevent slow disk I/O from blocking the high-frequency (5ms) polling loop, the system uses an asynchronous batch writing strategy. When the `BUFFER_SIZE` (default 2000) is reached, the buffer is moved to a background task for Parquet serialization.

*   **MAX_IN_FLIGHT_WRITES**: Limits concurrent writes (default 2) to provide backpressure.
*   **MissedTickBehavior::Skip**: Ensures the loop doesn't try to "catch up" if a disk write causes a temporary delay.

Sources: [src/main.rs:196-198](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L196-L198), [src/main.rs:244-247](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L244-L247), [src/main.rs:345-357](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L345-L357)

```mermaid
sequenceDiagram
    participant Poll as Poll Loop (5ms)
    participant Buffer as Sample Buffer
    participant Worker as Async Writer
    participant Disk as Parquet File

    loop Every 5ms
        Poll->>Buffer: Push GpuSample
        alt Buffer Full (2000 samples)
            Poll->>Worker: Spawn spawn_blocking(write_to_parquet)
            activate Worker
            Worker->>Disk: Write .parquet
            deactivate Worker
            Worker-->>Poll: JoinSet result
        end
    end
```
The sequence illustrates the decoupled relationship between the synchronous polling and asynchronous disk writing.
Sources: [src/main.rs:335-357](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L335-L357)

## Configuration and Session Management

Sessions are identified by a `SESSION_LABEL`, which is sanitized to ensure it remains a valid ASCII identifier. This label is critical for neuromorphic training as it allows grouping datasets by specific titles or workloads.

| Configuration Variable | Description | Default Value |
| :--- | :--- | :--- |
| `SESSION_LABEL` | Unique tag for the current training run (e.g., `kcd2`, `cp2077`). | `""` (Empty) |
| `POLL_INTERVAL_MS` | Frequency of hardware polling in milliseconds. | `5` |


Sources: [README.md:42-55](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L42-L55), [src/main.rs:143-170](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L143-L170), [src/main.rs:283-287](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L283-L287)

### Privacy and Path Redaction
Since telemetry might be collected on developer machines, the `privacy` module redacts absolute home paths in error logs to prevent leaking personal information.

Sources: [src/privacy.rs:5-24](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L5-L24)

## Summary
The Neuromorphic SNN Training Use Case provides a robust infrastructure for high-fidelity hardware telemetry collection. By utilizing a non-blocking architecture, precise CPU/GPU signal mapping, and structured Parquet output, it enables the creation of datasets specifically tailored for training spiking neural networks on real-world compute patterns.

Sources: [README.md:1-29](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L1-L29), [src/main.rs:359-382](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L359-L382)

### Training Mixes & Grouping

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
