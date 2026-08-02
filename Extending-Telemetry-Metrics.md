<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Extending Telemetry Metrics

Extending telemetry metrics in the `gaming-telemetry` project involves modifying the data collection pipeline that captures high-frequency GPU and CPU performance data. The system is designed to provide signals for neuromorphic Spiking Neural Network (SNN) training, mapping hardware states like power spikes and thermal throttling to an artificial "nervous system."

The architecture relies on the NVIDIA Management Library (NVML) for GPU metrics and Linux-specific interfaces (`hwmon` and `powercap`) for CPU metrics. Extending this system requires updating the central sampling data structures, enhancing the hardware-specific monitors, and ensuring the serialization layer (Parquet/Polars) reflects the new data points.

Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [src/main.rs:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L1-L10)

## Core Data Architecture

The telemetry pipeline follows a linear flow from hardware polling to asynchronous disk storage. Metrics are encapsulated in a central `GpuSample` struct before being batched and written to Parquet files.

### The Sample Lifecycle
1.  **Polling**: Hardware interfaces are queried at a configurable interval (default 5ms).
2.  **Buffering**: Samples are stored in a `Vec<GpuSample>` until a threshold (`BUFFER_SIZE`) is met.
3.  **Serialization**: The buffer is converted into a Polars `DataFrame`.
4.  **Persistence**: The `DataFrame` is written to a `.parquet` file via an asynchronous blocking task.

```mermaid
flowchart TD
    subgraph Collection_Layer
        NVML[NVIDIA NVML] --> Polling[Main Loop]
        CPU[CpuMonitor] --> Polling
    end
    
    subgraph Processing_Layer
        Polling --> Buffer[Vec GpuSample]
        Buffer -- "if len >= 2000" --> DataFrame[Polars DataFrame]
    end
    
    subgraph Storage_Layer
        DataFrame --> Parquet[ParquetWriter]
        Parquet --> Disk[Batch File .parquet]
    end

    Polling -- "interval_ms (default: 5)" --> Polling
```
Sources: [src/main.rs:125-144](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L125-L144), [src/main.rs:252-270](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L270), [src/main.rs:305-322](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L305-L322)

## Hardware Monitoring Modules

### GPU Telemetry (NVML)
The GPU metrics are gathered using the `nvml-wrapper` crate. To add new GPU metrics, the main loop in `src/main.rs` must call additional methods on the `device` object retrieved from `Nvml::init()`.

| Current Metric Category | Source Interface |
| :--- | :--- |
| Power & Thermal | `device.power_usage()`, `device.temperature()` |
| Clocks | `device.clock_info(Clock::Graphics / Memory)` |
| Throughput | `device.pcie_throughput(Receive / Send)` |
| Memory | `device.memory_info()` |
| Utilization | `device.encoder_utilization()`, `device.decoder_utilization()` |

Sources: [src/main.rs:271-290](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L290), [Cargo.toml:13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L13)

### CPU Telemetry (CpuMonitor)
The `CpuMonitor` struct in `src/cpu.rs` handles Linux-specific hardware monitoring. It discovers paths for `k10temp` (for AMD Ryzen temperatures) and `powercap` (for RAPL energy counters).

```mermaid
classDiagram
    class CpuMonitor {
        -last_energy_uj: u64
        -last_time: Instant
        -k10temp_base_path: Option<PathBuf>
        -rapl_path: Option<PathBuf>
        +new() CpuMonitor
        +poll() (f32, f32)
        +read_ccd1() f32
        +read_ccd2() f32
        -read_power_delta() f32
    }
```
The `poll()` method returns a tuple of `(tctl_c, power_w)`. Power is calculated as a time-delta of energy in microjoules (`uj`) over elapsed seconds.

Sources: [src/cpu.rs:11-23](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L11-L23), [src/cpu.rs:43-51](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L43-L51), [src/cpu.rs:81-100](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L81-L100)

## Implementation Steps for New Metrics

To extend the metrics, a developer must update three primary locations in the code:

### 1. Update `GpuSample` Struct
Add the new field to the `GpuSample` struct in `src/main.rs`. This struct represents a single point in time for all monitored hardware.

```rust
struct GpuSample {
    timestamp: DateTime<Utc>,
    session_label: String,
    // ... existing fields ...
    new_metric_field: u32, // Example extension
}
```
Sources: [src/main.rs:125-148](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L125-L148)

### 2. Update Polling Logic
Capture the data within the `loop` in `main()`. For CPU metrics, this may involve adding a new method to `CpuMonitor`.

```rust
// In src/main.rs main loop
let new_metric = device.some_nvml_method().unwrap_or(0);
// OR
let new_metric = cpu_monitor.read_new_sensor();
```
Sources: [src/main.rs:271-298](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L298), [src/cpu.rs:54-68](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L54-L68)

### 3. Update Parquet Serialization
The `write_to_parquet` function must be updated to include the new column in the Polars `DataFrame`.

```rust
fn write_to_parquet(samples: Vec<GpuSample>, batch_id: u32, output_dir: &Path) -> Result<()> {
    // 1. Collect field into a Vec
    let new_metrics: Vec<u32> = samples.iter().map(|s| s.new_metric_field).collect();

    // 2. Add to df! macro
    let mut df = df!(
        "timestamp_ms" => timestamps,
        "new_column_name" => new_metrics,
        // ...
    )?;
}
```
Sources: [src/main.rs:155-201](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L155-L201)

## System Constraints and Constants

When extending metrics, developers must respect the following system parameters to maintain performance and data integrity:

| Constant | Value | Description |
| :--- | :--- | :--- |
| `BUFFER_SIZE` | 2000 | Number of samples before a Parquet write is triggered (~10s at 5ms). |
| `MAX_IN_FLIGHT_WRITES` | 2 | Maximum concurrent Parquet write tasks to prevent I/O backpressure. |
| `POLL_INTERVAL_MS` | 5 (default) | The frequency of the collection loop, configurable via environment variable. |

Sources: [src/main.rs:149-151](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L149-L151), [src/main.rs:260-265](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L265)

## Privacy and Safety
Any new metrics that involve file paths or system identifiers must be processed through the `privacy` module. The `redact_personal_path` function is used to ensure that user-specific information (like `$HOME` paths) is redacted from logs and metadata before being sent to Sentry or saved in telemetry.

Sources: [src/privacy.rs:8-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L8-L25), [src/main.rs:219-222](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L219-L222)

## Summary
Extending the telemetry suite requires a coordinated update across the hardware discovery logic in `src/cpu.rs` or the NVML calls in `src/main.rs`, followed by schema updates in the `GpuSample` struct and the `write_to_parquet` serialization function. The use of asynchronous tasks and Polars DataFrames ensures that adding high-frequency metrics does not block the primary collection loop.

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
