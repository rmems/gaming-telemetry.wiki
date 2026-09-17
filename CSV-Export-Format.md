<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# CSV Export Format

The CSV Export Format is a stable, canonical data representation used to facilitate the replay of gaming telemetry data within the `corinth-canal` ecosystem. While the primary data collection engine writes high-frequency hardware metrics into Parquet batches, the CSV format serves as a simplified, 6-column schema specifically optimized for training Spiking Neural Networks (SNNs) and neuromorphic models.

This format abstracts complex GPU and CPU internals into a streamlined set of core signals: timestamp, temperature, and power consumption. This ensures compatibility with the `csv_replay` examples in downstream consumers.
Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [README.md:78-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L78-L85)

## Data Pipeline Architecture

The telemetry system follows a multi-stage pipeline where raw hardware signals are polled, buffered, stored in intermediate Parquet files, and finally exported to the canonical CSV format.

```mermaid
flowchart TD
    subgraph Capture_Phase [Capture Phase]
        NVML[NVIDIA NVML] -->|GPU Metrics| Main[src/main.rs]
        HWMON[Linux hwmon] -->|CPU Temps| Main
        RAPL[Powercap/RAPL] -->|CPU Energy| Main
        Main -->|GpuSample| Buffer[In-memory Buffer]
        Buffer -->|Batch Write| Parquet[Parquet Files]
    end

    subgraph Export_Phase [Export Phase]
        Parquet -->|export_csv bin| CSV[canonical.csv]
    end

    subgraph Consumer_Phase [Consumer Phase]
        CSV -->|csv_replay| Corinth[corinth-canal]
    end
```
The diagram above illustrates the flow from hardware sensors to the final CSV output required for neuromorphic training.
Sources: [README.md:78-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L78-L85), [src/main.rs:271-332](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L332), [src/cpu.rs:36-45](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L45)

## Canonical CSV Schema

The export process transforms the extensive internal `GpuSample` struct into a fixed 6-column header. This conversion includes unit normalization, such as converting milliwatts (mW) to watts (W).

### CSV Header Definition
`timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w,session_label`

### Field Specifications
| Column | Description | Data Source / Mapping |
| :--- | :--- | :--- |
| `timestamp_ms` | Unix epoch timestamp in milliseconds. | `timestamp.timestamp_millis()` |
| `gpu_temp_c` | GPU temperature in degrees Celsius. | `temperature_c` (NVML) |
| `gpu_power_w` | GPU power usage in Watts. | `power_usage_mw / 1000.0` |
| `cpu_tctl_c` | CPU control temperature (Tctl) in Celsius. | `cpu_tctl_c` (hwmon/k10temp) |
| `cpu_package_power_w` | CPU package power usage in Watts. | `cpu_package_power_w` (RAPL delta) |
| `session_label` | Sanitized session identifier (same for every row of a run). | `session_label` |

`session_label` is appended **last** so a consumer reading the original five columns positionally keeps working, while multi-title captures become separable — the whole point of recording the label in the first place. Missing sensor reads export as empty cells, never fabricated zeros (see [Parquet Output Schema](Parquet-Output-Schema)).

The column contract lives in `gaming_telemetry::export::CANONICAL_COLUMNS`, not inside the `export_csv` binary, so the column set and batch ordering are unit-tested. `export_csv` accepts a whole session directory (exports every batch in order under one header) or a single batch file.

Sources: [README.md:69-76](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L69-L76), [src/main.rs:135-154](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L135-L154), [src/cpu.rs:48-55](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L48-L55)

## Data Source Mapping

The values in the CSV export are derived from the following internal components:

### GPU Telemetry (NVML)
GPU metrics are gathered using the `nvml-wrapper` crate. While the internal Parquet format stores raw values like `power_usage_mw` (u32), the CSV exporter converts these to floating-point Watts for the `gpu_power_w` column.
Sources: [src/main.rs:286-291](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L286-L291), [README.md:75](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L75)

### CPU Telemetry (hwmon & RAPL)
CPU data is managed by the `CpuMonitor` class, which handles:
*   **Thermal Data**: Reads from `/sys/class/hwmon` searching for the `k10temp` driver.
*   **Power Data**: Calculates package power by measuring the delta of energy counters (in microjoules) over the time elapsed between polls.
Sources: [src/cpu.rs:9-34](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L9-L34), [src/cpu.rs:77-100](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L100)

```mermaid
sequenceDiagram
    participant S as Hardware Sensors
    participant M as CpuMonitor (src/cpu.rs)
    participant E as export_csv
    
    S->>M: Read energy_uj (current)
    M->>M: Calculate Delta (current - last)
    M->>M: Divide by elapsed_sec
    M-->>E: Return cpu_package_power_w (f32)
    E->>E: Write to CSV Column 5
```
This sequence shows the transformation of raw microjoule energy counters into the power wattage found in the CSV.
Sources: [src/cpu.rs:77-98](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L98)

## Export Implementation Details

The export functionality is typically invoked via a separate binary (`export_csv`). It processes specific Parquet batches generated by the main collector.

*   **Input**: `gpu_telemetry_v2_batch_N.parquet`
*   **Logic**: The internal `write_to_parquet` function in `main.rs` defines the structure of the source data, which includes additional fields (like PCIe throughput and VRAM) that are stripped during CSV export to maintain the "canonical" replay contract.
*   **Privacy**: During export or logging of paths, the system uses `privacy::redact_personal_path` to ensure `$HOME` directories are replaced with a generic `$HOME` string, preventing sensitive path leakage in exported metadata or logs.

Sources: [README.md:65-71](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L65-L71), [src/main.rs:156-193](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L156-L193), [src/privacy.rs:24-29](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L24-L29)

## Summary

The CSV Export Format provides a rigid, high-compatibility interface between the high-frequency hardware collector and neuromorphic training tools. By standardizing on five key metrics (Timestamp, GPU/CPU Temp, and GPU/CPU Power), the project ensures that telemetry data can be replayed consistently regardless of the specific game session or hardware iterations recorded in the underlying Parquet batches.
Sources: [README.md:78-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L78-L85)

### Data Batching Mechanism

<details>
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
