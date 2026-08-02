<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Signal Replay Pipeline

The Signal Replay Pipeline is a high-frequency data ingestion and processing framework designed to capture workstation telemetry (CPU and GPU) and transform it into a format suitable for Neuromorphic / Spiking Neural Network (SNN) training. The system is game-agnostic, treating hardware signals like PCIe throughput, power spikes, and thermal throttling as an artificial "nervous system" that models can learn from to understand compute load dynamics.

Sources: [README.md:3-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L12), [src/main.rs:114-135](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L114-L135)

The pipeline follows a structured flow from raw hardware polling via NVML and Linux `sysfs` to intermediate Parquet batch storage, and finally to a canonical CSV format required by downstream replay tools like `corinth-canal`.

Sources: [README.md:88-92](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L88-L92), [src/main.rs:277-330](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L277-L330)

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
Sources: [README.md:52-54](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L52-L54), [src/main.rs:260-264](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L264), [src/main.rs:277-330](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L277-L330)

## Telemetry Collection

Collection involves querying NVIDIA NVML for GPU metrics and Linux-specific interfaces for CPU metrics.

### Hardware Interfaces
- **GPU (NVML)**: Captures power usage, temperature, clocks, PCIe throughput, and throttle reasons. Sources: [src/main.rs:281-294](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L281-L294)
- **CPU (k10temp/RAPL)**: Captures Tctl, CCD temperatures, and package power through `sysfs` energy counters. Sources: [src/cpu.rs:50-90](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L50-L90)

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

Sources: [src/main.rs:114-135](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L114-L135), [src/main.rs:159-179](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L159-L179)

## Storage and Batching

To prevent I/O blocking high-frequency collection, the pipeline implements a buffered writing strategy with backpressure.

### Batch Processing Logic
1.  **Buffering**: Data is held in a `Vec<GpuSample>` with a capacity of 2000 samples (approx. 10 seconds of data at 5ms polling). Sources: [src/main.rs:137](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L137), [src/main.rs:261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L261)
2.  **Async Writing**: When the buffer is full, it is swapped and spawned as a blocking task using `tokio::task::spawn_blocking` to write a Parquet file. Sources: [src/main.rs:205-219](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L205-L219)
3.  **Backpressure**: The system limits `MAX_IN_FLIGHT_WRITES` (default: 2) to ensure slow disks do not lead to unbounded memory growth. Sources: [src/main.rs:139](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L139), [src/main.rs:232-248](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L232-L248)

```mermaid
sequenceDiagram
    participant Loop as Main Polling Loop
    participant Buf as Buffer (Vec)
    participant Disk as Parquet Writer (Blocking)

    loop Every 5ms
        Loop->>Buf: Push GpuSample
        alt Buffer Full (2000 samples)
            Loop->>Buf: Swap Buffer
            Loop->>Disk: spawn_blocking(write_to_parquet)
            Note over Loop, Disk: Max 2 in-flight writes
        end
    end
```
Sources: [src/main.rs:260-330](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L330), [src/main.rs:232-248](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L232-L248)

## Canonical Replay Format

Downstream consumers (e.g., `corinth-canal`) require a stable 5-column CSV schema. This is generated via the `export_csv` utility from the Parquet batches.

| Column | Description | Source File Reference |
| :--- | :--- | :--- |
| `timestamp_ms` | Unix timestamp in milliseconds | [src/main.rs:142](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L142) |
| `gpu_temp_c` | GPU temperature in Celsius | [src/main.rs:146](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L146) |
| `gpu_power_w` | GPU power usage (`power_usage_mw / 1000.0`) | [README.md:84](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L84) |
| `cpu_tctl_c` | CPU package temperature | [src/main.rs:154](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L154) |
| `cpu_package_power_w` | CPU power calculated via energy delta | [src/cpu.rs:77-96](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L96) |

Sources: [README.md:76-86](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L76-L86)

## Security and Privacy

The pipeline includes redaction utilities to ensure absolute system paths (like home directories) are not leaked into error logs or telemetry metadata.

- **`redact_home`**: Replaces the `$HOME` path string with the literal `$HOME` token.
- **`redact_personal_path`**: Wrapper for path cleaning, intended to prevent leaking Steam or Proton directory structures.
- **`sanitize_session_label`**: Restricts `SESSION_LABEL` to ASCII alphanumeric characters, underscores, and dashes to prevent command injection or path traversal when labels are used in directory names.

Sources: [src/privacy.rs:10-30](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L10-L30), [src/main.rs:98-105](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L98-L105)

## Pipeline Configuration

Configuration is managed primarily through environment variables:

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `SESSION_LABEL` | N/A (Required) | Identifier for the game/workload session |
| `POLL_INTERVAL_MS` | `5` | Polling frequency for telemetry |
| `AGENTOS_GIT_SHA` | "unknown" | Embedded in metadata for build traceability |
| `SENTRY_AUTH_TOKEN` | (Optional) | Enables error tracking and crash reporting |

Sources: [src/main.rs:20-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L20-L25), [src/main.rs:109-112](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L109-L112), [src/main.rs:255-260](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L255-L260)


## Data Management & Flow

### Parquet Batch Writer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
