<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Export CSV Utility

The Export CSV Utility is a specialized tool within the Gaming Telemetry project designed to convert high-frequency hardware telemetry data from its raw Parquet storage format into a simplified, canonical CSV format. This utility serves as a bridge between the data collection phase—which captures extensive GPU and CPU metrics for neuromorphic training—and the `corinth-canal` replay system, which requires a specific 6-column schema for processing.

Sources: [README.md:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L10), [README.md:84-86](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L84-L86)

## Overview and Purpose

The utility facilitates the transformation of `gpu_telemetry_v2_batch_N.parquet` files, which contain 19 detailed telemetry fields, into a stable `canonical.csv` file. This conversion filters out training-specific metadata like `session_label` and detailed GPU state masks, focusing only on the core temporal and thermal/power metrics required for replaying compute workloads.

Sources: [README.md:68-82](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L68-L82), [src/main.rs:136-155](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L155)

## Data Flow Architecture

The data flow starts with the `gaming-telemetry` collector, which streams data into Parquet batches. The `export_csv` binary then processes these batches to generate the final CSV output used by external tools.

```mermaid
flowchart TD
    subgraph Collection
        A[NVIDIA NVML] --> C[main.rs Collector]
        B[Linux hwmon/RAPL] --> C
    end
    
    subgraph Storage
        C --> D[(Parquet Batches)]
    end
    
    subgraph Transformation
        D --> E[export_csv Utility]
        E --> F[canonical.csv]
    end
    
    subgraph Consumer
        F --> G[corinth-canal Replay]
    end
```
*The diagram illustrates the pipeline from hardware sensors to the final canonical CSV format.*
Sources: [README.md:84-86](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L84-L86), [src/main.rs:260-280](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L280)

## Canonical Schema Definition

The utility produces a specific header and data structure. While the source Parquet files contain a wide array of metrics (including PCIe throughput, fan speeds, and memory utilization), the `export_csv` utility isolates five key signals.

### Output Header
`timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w`

### Field Mapping and Transformation
| CSV Column | Source Parquet Field | Transformation / Logic |
| :--- | :--- | :--- |
| `timestamp_ms` | `timestamp_ms` | Milliseconds since epoch (UTC) |
| `gpu_temp_c` | `temperature_c` | Direct mapping of GPU Celsius |
| `gpu_power_w` | `power_usage_mw` | `power_usage_mw / 1000.0` |
| `cpu_tctl_c` | `cpu_tctl_c` | CPU Package Temperature |
| `cpu_package_power_w` | `cpu_package_power_w` | Derived from RAPL energy delta |

Sources: [README.md:76-82](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L76-L82), [src/main.rs:115-135](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L115-L135), [src/cpu.rs:77-100](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L100)

## Component Logic

### Input: Parquet Batch Structure
The utility reads from batches defined in the `GpuSample` structure. These samples are collected every 5ms (by default) and written in batches of 2000.
Sources: [src/main.rs:105-133](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L105-L133), [src/main.rs:245-250](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L245-L250)

### Processing: Unit Conversion
A critical step in the export process is the conversion of milliwatts to watts for GPU power usage. While the collector records `power_usage_mw` from the NVML `device.power_usage()` call, the `export_csv` utility outputs `gpu_power_w`.
Sources: [README.md:82](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L82), [src/main.rs:260-265](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L265)

### Output: Generation Command
The utility is invoked via the Cargo build system, targeting the `export_csv` binary:

```bash
cargo run --bin export_csv -- "$SESSION_DIR/batch_1.parquet" canonical.csv
```
Sources: [README.md:74-76](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L74-L76)

## Dependencies and Environment

The utility relies on the `polars` framework for efficient Parquet reading and data manipulation, as specified in the project configuration.

```toml
[dependencies]
nvml-wrapper = { version = "0.13.0", features = ["serde"] }
tokio = { version = "1.53.1", features = ["full"] }
polars = { version = "0.55.2", features = ["parquet", "lazy"] }
```
Sources: [Cargo.toml:11-13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L11-L13)

## Privacy and Path Redaction
During the export process, if errors occur (such as file access issues), the system utilizes privacy utilities to ensure that absolute paths (e.g., `/home/user/...`) are redacted to `$HOME` before being written to stderr (Sentry was removed; the whole error chain is flattened through the redactor because polars embeds absolute paths in its own error messages).
Sources: [src/privacy.rs:16-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L16-L25), [src/main.rs:188-195](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L188-L195)

## Summary
The Export CSV Utility is a vital transformation layer that converts comprehensive hardware telemetry into a simplified, standardized format. By projecting the full schema down to the 6 canonical columns (`CANONICAL_COLUMNS` in `gaming_telemetry::export`) and performing necessary unit conversions (mW to W), it ensures compatibility with the downstream `corinth-canal` replay ecosystem while maintaining the temporal integrity of high-frequency (200Hz) telemetry data.

### Query Helper Utility

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
