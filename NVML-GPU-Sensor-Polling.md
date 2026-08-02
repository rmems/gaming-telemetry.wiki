<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# NVML GPU Sensor Polling

## Introduction

The NVML GPU Sensor Polling system is a high-frequency telemetry collector designed to capture detailed hardware performance metrics for Spiking Neural Network (SNN) training. It leverages the NVIDIA Management Library (NVML) to interface directly with NVIDIA GPUs, specifically optimized for high-end hardware like the RTX 5080. The system operates as a game-agnostic collector, recording signals such as power spikes, PCIe throughput, and thermal throttling bitmasks to map compute load movements.

Sources: [README.md:1-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L15), [src/main.rs:252-254](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L254)

The collector runs as a background process, sampling hardware state at a default interval of 5ms. It aggregates these samples into memory buffers before asynchronously flushing them to disk in Parquet format. This architecture ensures minimal interference with the workstation's gaming performance while maintaining high-fidelity data capture for neuromorphic research.

Sources: [README.md:46-48](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L46-L48), [src/main.rs:118-120](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L120), [src/main.rs:256-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L256-L261)

## System Architecture

The polling engine is built on an asynchronous runtime (Tokio) that manages a high-precision interval timer and concurrent file I/O operations.

### Polling Loop and Data Flow

The core of the system is a `tokio::select!` loop that triggers based on a configurable ticker. On every tick, the application queries the GPU via the `nvml_wrapper` and synchronously polls CPU sensors via the `CpuMonitor`.

```mermaid
flowchart TD
    Start[Start Polling Loop] --> Tick{Interval Tick?}
    Tick -->|Yes| PollGPU[Query NVML GPU Sensors]
    Tick -->|Yes| PollCPU[Query Linux CPU Sensors]
    PollGPU --> CreateSample[Generate GpuSample Struct]
    PollCPU --> CreateSample
    CreateSample --> Buffer[Push to Buffer]
    Buffer --> Full{Buffer Full?}
    Full -->|No| Start
    Full -->|Yes| AsyncWrite[Spawn Async Parquet Write]
    AsyncWrite --> Start
    Start --> Signal[Ctrl+C Received]
    Signal --> Shutdown[Flush Buffer & Shutdown]
```
The diagram shows the cyclic nature of the telemetry collection and the transition from synchronous polling to asynchronous batch writing.
Sources: [src/main.rs:269-325](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L269-L325), [src/main.rs:175-195](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L175-L195)

### Data Structures

The primary unit of data is the `GpuSample` struct, which encapsulates both GPU and CPU telemetry.

| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp` | `DateTime<Utc>` | Precise UTC time of the sample. |
| `power_usage_mw` | `u32` | GPU power draw in milliwatts. |
| `graphics_clock_mhz` | `u32` | Current frequency of the graphics clock. |
| `pcie_rx_kbps` | `u32` | PCIe receive throughput. |
| `throttle_reasons` | `u64` | Bitmask of hardware throttling reasons. |
| `cpu_tctl_c` | `f32` | CPU package temperature (Tctl). |
| `cpu_package_power_w`| `f32` | CPU power draw calculated via energy delta. |

Sources: [src/main.rs:100-116](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L100-L116), [src/main.rs:136-155](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L155)

## Sensor Integration

### NVIDIA NVML Interface
The system initializes NVML and targets the first available GPU (`index 0`). It captures a wide array of metrics using the `nvml_wrapper` crate.

*   **Clocks & Power**: Monitors `Clock::Graphics` and `Clock::Memory` along with power usage in milliwatts.
*   **Utilisation**: Records encoder and decoder utilization percentages.
*   **Memory**: Tracks VRAM used and total capacity in MB.
*   **Performance State**: Captures the current P-State and throttle reason bitmasks.

Sources: [src/main.rs:252-254](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L254), [src/main.rs:271-286](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L286), [Cargo.toml:10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L10)

### CPU Monitoring (k10temp & RAPL)
While primarily focused on GPU telemetry, the system integrates CPU metrics to provide a holistic view of the system state. This is handled by the `CpuMonitor` module.

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant Monitor as CpuMonitor
    participant HWMON as /sys/class/hwmon
    participant RAPL as /sys/class/powercap

    Main->>Monitor: poll()
    Monitor->>HWMON: Read temp1_input (Tctl)
    Monitor->>RAPL: Read energy_uj
    Note right of Monitor: Calculate Power = (Delta Energy) / (Delta Time)
    Monitor-->>Main: (tctl_c, power_w)
```
The sequence shows how the CPU monitor derives power consumption by calculating the change in energy counters over time.
Sources: [src/cpu.rs:35-40](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L35-L40), [src/cpu.rs:71-92](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L71-L92)

## Storage and Backpressure

To prevent I/O blocking from affecting the polling frequency, the system employs a batch-writing strategy with built-in backpressure.

*   **Batching**: Samples are stored in a vector with a capacity of `2000` (approximately 10 seconds of data at 5ms intervals).
*   **Asynchronous Writing**: Once the buffer is full, it is handed off to a `spawn_blocking` task that uses the `Polars` library to write a Parquet file.
*   **Backpressure**: The system limits the number of "in-flight" Parquet writes to `2`. If the disk is slow and the limit is reached, the collector will wait for a write to complete before accepting new samples, skipping ticks if necessary.

Sources: [src/main.rs:118-120](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L120), [src/main.rs:197-213](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L197-L213), [src/main.rs:260-262](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L262)

## Configuration and Environment

The collector is configured primarily through environment variables, facilitating easy integration into different gaming sessions without recompilation.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SESSION_LABEL` | N/A | Mandatory label for the run (e.g., `kcd2`, `cp2077`). |
| `POLL_INTERVAL_MS`| `5` | Frequency of sensor polling in milliseconds. |
| `SENTRY_AUTH_TOKEN`| N/A | DSN for error reporting and telemetry via Sentry. |

Sources: [src/main.rs:88-91](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L88-L91), [src/main.rs:256-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L256-L261), [src/main.rs:65-68](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L65-L68)

## Conclusion
NVML GPU Sensor Polling provides a robust, high-frequency data collection mechanism for hardware telemetry. By combining direct NVML access with Linux kernel energy counters and an asynchronous batching architecture, it captures the "excitatory" and "inhibitory" signals of a high-performance workstation under load, creating a detailed dataset suitable for training neuromorphic models.

Sources: [README.md:5-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L12), [src/main.rs:324-325](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L324-L325) assistant<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
