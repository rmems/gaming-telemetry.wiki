<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Parquet Output Schema

The Parquet Output Schema defines the structure and data types for high-frequency telemetry data captured by the `gaming-telemetry` collector. This schema is optimized for Spiking Neural Network (SNN) training, mapping hardware signals—such as power spikes and thermal throttling—to excitatory and inhibitory inputs within a neuromorphic "nervous system."

The collector captures metrics from NVIDIA GPUs via NVML and Linux CPUs via `hwmon` and `RAPL` energy counters. These metrics are buffered in memory and written as versioned Parquet batches (e.g., `gpu_telemetry_v2_batch_N.parquet`) to support efficient downstream querying and conversion.

Sources: [README.md:3-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L12), [src/main.rs:172-178](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L178)

## Data Structure and Fields

The schema is represented internally by the `GpuSample` struct and translated into a Polars `DataFrame` for Parquet serialization. It encompasses GPU utilization, power, thermal status, and CPU performance metrics.

### Telemetry Field Definitions

| Column Name | Type | Description |
|:---|:---|:---|
| `timestamp_ms` | `i64` | UTC timestamp in milliseconds. |
| `session_label` | `String` | Sanitized ASCII identifier for the gaming session (e.g., `kcd2`, `cp2077`). |
| `power_usage_mw` | `u32` | GPU power draw in milliwatts. |
| `temperature_c` | `u32` | GPU core temperature in Celsius. |
| `graphics_clock_mhz` | `u32` | Current GPU graphics clock frequency. |
| `memory_clock_mhz` | `u32` | Current GPU memory clock frequency. |
| `pcie_rx_kbps` | `u32` | PCIe receive throughput in Kilobits per second. |
| `pcie_tx_kbps` | `u32` | PCIe transmit throughput in Kilobits per second. |
| `pstate` | `u32` | GPU performance state (higher values usually indicate lower power states). |
| `throttle_reasons_bitmask` | `u64` | Bitmask representing reasons for GPU throttling (e.g., thermal, power). |
| `fan_speed_perc` | `u32` | GPU fan speed as a percentage of maximum. |
| `memory_used_mb` | `u64` | Dedicated VRAM currently in use. |
| `memory_total_mb` | `u64` | Total dedicated VRAM available on the device. |
| `encoder_util_perc` | `u32` | Video encoder utilization percentage. |
| `decoder_util_perc` | `u32` | Video decoder utilization percentage. |
| `cpu_tctl_c` | `f32` | CPU Tctl (Package) temperature in Celsius. |
| `cpu_ccd1_c` | `f32` | Temperature of CPU Core Complex Die 1. |
| `cpu_ccd2_c` | `f32` | Temperature of CPU Core Complex Die 2. |
| `cpu_package_power_w` | `f32` | CPU package power consumption in Watts (calculated via energy delta). |

Sources: [src/main.rs:136-170](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L170), [src/main.rs:271-290](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L290), [src/cpu.rs:36-69](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L69)

## Missing Measurements: Null vs 0

Every NVML and CPU **sensor** column is **nullable**. A null means *not measured*, never *measured zero*: a failed NVML call (power, temp, clocks, PCIe, fan, VRAM, encoder/decoder, pstate, throttle) or an unreadable CPU sensor now writes `null` instead of a plausible `0`. (Earlier builds used `unwrap_or(0)`, fabricating zeros that downstream ETL refuses.)

A successful read of `0` -- idle encoder, idle PCIe, P0, no throttle, fan stopped -- stays `0`. `session_label` and `timestamp_ms` stay required.

## Data Flow Architecture

The telemetry system utilizes an asynchronous buffering strategy to minimize the impact of I/O latency on high-frequency sampling (defaulting to 5ms intervals).

### Telemetry Collection Flow
The following diagram illustrates the flow from hardware sensors through the internal `GpuSample` buffer into the final Parquet file format.

```mermaid
flowchart TD
    subgraph Sensors
        NVML[NVIDIA NVML]
        HWMON[Linux hwmon/k10temp]
        RAPL[Powercap/RAPL]
    end

    subgraph Collector_Logic[Main Collector Loop]
        Poll[Poll Sensors every 5ms]
        Sample[Create GpuSample Struct]
        Buffer[(Memory Buffer: 2000 samples)]
    end

    subgraph Async_IO[Parquet Writer]
        Polars[Polars DataFrame Conversion]
        Write[Async Disk Write]
    end

    NVML --> Poll
    HWMON --> Poll
    RAPL --> Poll
    Poll --> Sample
    Sample --> Buffer
    Buffer -- "Buffer Full / Shutdown" --> Polars
    Polars --> Write
```
The collector uses `tokio::task::spawn_blocking` to handle Parquet serialization and disk I/O, ensuring that sensor polling remains responsive even during heavy disk activity.

Sources: [src/main.rs:172-230](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L230), [src/main.rs:252-258](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L258)

## Implementation Details

### Parquet Serialization Logic
The project utilizes the `polars` library with the `parquet` feature enabled to handle file creation. Samples are accumulated into a `Vec<GpuSample>` until the `BUFFER_SIZE` (default 2000) is reached, representing approximately 10 seconds of telemetry at 5ms polling.

```rust
// src/main.rs:172-208
fn write_to_parquet(samples: Vec<GpuSample>, batch_id: u32, output_dir: &Path) -> Result<()> {
    // ... vector mapping ...
    let mut df = df!(
        "timestamp_ms" => timestamps,
        "session_label" => session_labels,
        "power_usage_mw" => power,
        // ... other fields ...
    )?;

    let filename = output_dir.join(format!("gpu_telemetry_v2_batch_{}.parquet", batch_id));
    let file = File::create(&filename)?;
    ParquetWriter::new(file).finish(&mut df)?;
    Ok(())
}
```
Sources: [src/main.rs:172-212](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L212), [Cargo.toml:13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L13)

### CPU Metric Derivation
While GPU metrics are largely read as point-in-time values from NVML, CPU power is derived from RAPL energy counters. The `CpuMonitor` tracks the energy delta (`microjoules`) over the time elapsed between polls to calculate an accurate Wattage value.

```mermaid
sequenceDiagram
    participant CM as CpuMonitor
    participant RAPL as /sys/class/powercap
    Note over CM: poll() called
    CM->>RAPL: Read energy_uj
    Note over CM: Calculate delta_uj = current - last
    Note over CM: Calculate power_w = (delta / 1e6) / elapsed_sec
    CM-->>CM: Update last_time & last_energy
```
Sources: [src/cpu.rs:36-84](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L84)

## Privacy and Data Integrity

The schema enforces data sanitization and privacy through two primary mechanisms:
1.  **Session Sanitization**: The `session_label` is filtered to allow only alphanumeric characters, underscores, dashes, and periods, with a maximum length of 64 characters to prevent injection or path traversal issues.
2.  **Path Redaction**: Any absolute system paths (e.g., in error logs) are redacted to replace user home directories with the `$HOME` literal.

Sources: [src/main.rs:118-124](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L124), [src/privacy.rs:13-28](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L13-L28)

## Summary

The Parquet Output Schema provides a high-fidelity record of system state during gaming workloads. By combining raw NVIDIA hardware metrics with derived CPU power consumption and session metadata, it creates a robust dataset suitable for training neuromorphic models. The use of versioned batches and the Polars library ensures that data is stored efficiently and remains accessible for high-performance analysis tools like DuckDB or custom CSV exporters.

Sources: [README.md:14-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L14-L25), [src/main.rs:205-212](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L205-L212)

### CSV Export Format

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
