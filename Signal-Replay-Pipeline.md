<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Signal Replay Pipeline

The Signal Replay Pipeline is a high-frequency data ingestion and processing framework designed to capture workstation telemetry (CPU and GPU) and transform it into a format suitable for Neuromorphic / Spiking Neural Network (SNN) training. The system is game-agnostic, treating hardware signals like PCIe throughput, power spikes, and thermal throttling as an artificial "nervous system" that models can learn from to understand compute load dynamics.

Sources: [README.md:3-16](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L3-L16), [src/main.rs:152-173](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L152-L173)

The pipeline follows a structured flow from raw hardware polling via NVML and Linux `sysfs` to intermediate Parquet batch storage, and finally to a canonical CSV format required by downstream replay tools like `corinth-canal`.

Sources: [README.md:92-96](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L92-L96), [src/main.rs:319-372](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L319-L372)

## Pipeline Architecture

The architecture is divided into three primary phases: high-frequency collection, buffered batching, and canonical export.

### Data Flow Overview

The following diagram illustrates the lifecycle of a telemetry signal from hardware sensors to the final replay format.

```mermaid
flowchart TD
    subgraph Hardware_Layer
        GPU[NVIDIA GPU NVML]
        CPU[k10temp / RAPL]
    end

    subgraph Collector_Main_Loop
        Poll[Poll Loop 5ms]
        Buffer[Memory Buffer 2000 samples]
    end

    subgraph Storage
        Parquet[(Parquet Batches)]
    end

    subgraph Export_Phase
        CSV_Tool[export_csv utility]
        Canonical[canonical.csv]
    end

    GPU --> Poll
    CPU --> Poll
    Poll --> Buffer
    Buffer -- "Async Write" --> Parquet
    Parquet --> CSV_Tool
    CSV_Tool --> Canonical
    Canonical -- "Replay" --> Corinth[corinth-canal]
```
The collector utilizes an async loop to poll hardware every 5ms (configurable), accumulating samples in a memory buffer before flushing to disk as Parquet files.
Sources: [README.md:56-58](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L56-L58), [src/main.rs:256-259](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L256-L259), [src/main.rs:319-372](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L319-L372)

## Telemetry Collection

Collection involves querying NVIDIA NVML for GPU metrics and Linux-specific interfaces for CPU metrics.

### Hardware Interfaces
- **GPU (NVML)**: Captures power usage, temperature, clocks, PCIe throughput, and throttle reasons. Sources: [src/main.rs:323-336](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L323-L336)
- **CPU (k10temp/RAPL)**: Captures Tctl, CCD temperatures, and package power through `sysfs` energy counters. Sources: [src/cpu.rs:50-90](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L50-L90)

### Captured Data Model
Each telemetry sample is stored in the `GpuSample` structure, which includes the following fields:

| Field Group | Metrics |
| :--- | :--- |
| **Identifiers** | `timestamp`, `session_label` |
| **GPU Power/Thermal** | `power_usage_mw`, `temperature_c`, `fan_speed_perc` |
| **GPU Clock/Mem** | `graphics_clock_mhz`, `memory_clock_mhz`, `memory_used_mb`, `memory_total_mb` |
| **GPU Throughput** | `pcie_rx_kbps`, `pcie_tx_kbps`, `encoder_util_perc`, `decoder_util_perc` |
| **GPU State** | `pstate`, `throttle_reasons_bitmask` |
| **CPU Metrics** | `cpu_tctl_c`, `cpu_ccd1_c`, `cpu_ccd2_c`, `cpu_package_power_w` |

Sources: [src/main.rs:152-173](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L152-L173), [src/main.rs:197-217](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L197-L217)

## Storage and Batching

To prevent I/O blocking high-frequency collection, the pipeline implements a buffered writing strategy with backpressure.

### Batch Processing Logic
1.  **Buffering**: Data is held in a `Vec<GpuSample>` with a capacity of 2000 samples (approx. 10 seconds of data at 5ms polling). Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:215](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
2.  **Async Writing**: When the buffer is full, it is swapped and spawned as a blocking task using `tokio::task::spawn_blocking` to write a Parquet file. Sources: [src/main.rs:247-261](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L247-L261)
3.  **Backpressure**: The system limits `MAX_IN_FLIGHT_WRITES` (default: 2) to ensure slow disks do not lead to unbounded memory growth. Sources: [src/main.rs:23](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L23), [src/main.rs:42-96](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L42-L96)

```mermaid
sequenceDiagram
    participant PollLoop as Main Polling Loop
    participant Buf as Buffer (Vec)
    participant Disk as Parquet Writer (Blocking)

    loop Every 5ms
        PollLoop->>Buf: Push GpuSample
        alt Buffer Full (2000 samples)
            PollLoop->>Buf: Swap Buffer
            PollLoop->>Disk: spawn_blocking(write_to_parquet)
            Note over PollLoop, Disk: Max 2 in-flight writes
        end
    end
```
Sources: [src/main.rs:302-372](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L372), [src/main.rs:42-96](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L42-L96)

## Canonical Replay Format

Downstream consumers (e.g., `corinth-canal`) require the stable canonical CSV schema (6 columns: the five measurement columns plus `session_label` last). This is generated via the `export_csv` utility from the Parquet batches.

| Column | Description | Source File Reference |
| :--- | :--- | :--- |
| `timestamp_ms` | Unix timestamp in milliseconds | [src/main.rs:21](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L21) |
| `gpu_temp_c` | GPU temperature in Celsius | [src/main.rs:117](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L117) |
| `gpu_power_w` | GPU power usage (`power_usage_mw / 1000.0`) | [README.md:190](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L190) |
| `cpu_tctl_c` | CPU package temperature | [src/main.rs:39](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L39) |
| `cpu_package_power_w` | CPU power calculated via energy delta | [src/cpu.rs:77-96](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L77-L96) |

Sources: [README.md:80-90](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L80-L90)

## Security and Privacy

The pipeline includes redaction utilities to ensure absolute system paths (like home directories) are not leaked into error logs or telemetry metadata.

- **`redact_home`**: Replaces the `$HOME` path string with the literal `$HOME` token.
- **`redact_personal_path`**: Wrapper for path cleaning, intended to prevent leaking Steam or Proton directory structures.
- **`sanitize_session_label`**: Restricts `SESSION_LABEL` to ASCII alphanumeric characters, underscores, and dashes to prevent command injection or path traversal when labels are used in directory names.

Sources: [src/privacy.rs:10-30](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L10-L30), [src/main.rs:136-143](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L136-L143)

## Pipeline Configuration

Configuration is managed primarily through environment variables:

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `SESSION_LABEL` | N/A (Required) | Identifier for the game/workload session |
| `POLL_INTERVAL_MS` | `5` | Polling frequency for telemetry |
| `AGENTOS_GIT_SHA` | "unknown" | Embedded in metadata for build traceability |


Sources: [src/main.rs:20-25](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L20-L25), [src/main.rs:147-150](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L147-L150), [src/main.rs:251-256](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L251-L256)


## Data Management & Flow

### Parquet Batch Writer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
