<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Export CSV Utility

The Export CSV Utility is a specialized tool within the Gaming Telemetry project designed to convert high-frequency hardware telemetry data from its raw Parquet storage format into a simplified, canonical CSV format. This utility serves as a bridge between the data collection phase—which captures extensive GPU and CPU metrics for neuromorphic training—and the `corinth-canal` replay system, which requires a specific 6-column schema for processing.

Sources: [README.md:1-14](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L1-L14), [README.md:88-90](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L88-L90)

## Overview and Purpose

The utility facilitates the transformation of `gpu_telemetry_v2_batch_N.parquet` files, which contain 19 detailed telemetry fields, into a stable `canonical.csv` file. This conversion drops detailed GPU state masks and keeps the core temporal and thermal/power metrics required for replaying compute workloads, plus `session_label` as the last column so multi-title captures stay separable.

Sources: [README.md:72-86](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L72-L86), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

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
Sources: [README.md:88-90](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L88-L90), [src/main.rs:302-322](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L322)

## Canonical Schema Definition

The utility produces a specific header and data structure. While the source Parquet files contain a wide array of metrics (including PCIe throughput, fan speeds, and memory utilization), the `export_csv` utility keeps five signals plus `session_label` (the `CANONICAL_COLUMNS` constant in `src/export.rs`). `session_label` is appended last so a consumer that reads the original five columns by position keeps working.

### Output Header
`timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w,session_label`

### Field Mapping and Transformation
| CSV Column | Source Parquet Field | Transformation / Logic |
| :--- | :--- | :--- |
| `timestamp_ms` | `timestamp_ms` | Milliseconds since epoch (UTC) |
| `gpu_temp_c` | `temperature_c` | Direct mapping of GPU Celsius |
| `gpu_power_w` | `power_usage_mw` | `power_usage_mw / 1000.0` |
| `cpu_tctl_c` | `cpu_tctl_c` | CPU Package Temperature |
| `cpu_package_power_w` | `cpu_package_power_w` | Derived from RAPL energy delta |
| `session_label` | `session_label` | Passed through unchanged |

A sensor value that wasn't measured is written as an empty CSV cell, never a fabricated `0`.

Sources: [src/export.rs:24-36](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/export.rs#L24-L36), [src/export.rs:122-131](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/export.rs#L122-L131), [src/bin/export_csv.rs:1-10](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/bin/export_csv.rs#L1-L10)

Sources: [README.md:80-86](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L80-L86), [src/main.rs:153-173](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L153-L173), [src/cpu.rs:77-100](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L77-L100)

## Component Logic

### Input: Parquet Batch Structure
The utility reads from batches defined in the `GpuSample` structure. These samples are collected every 5ms (by default) and written in batches of 2000.
Sources: [src/main.rs:143-171](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L143-L171), [src/main.rs:237-246](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L246)

### Processing: Unit Conversion
A critical step in the export process is the conversion of milliwatts to watts for GPU power usage. While the collector records `power_usage_mw` from the NVML `device.power_usage()` call, the `export_csv` utility outputs `gpu_power_w`.
Sources: [README.md:2](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L2), [src/main.rs:302-307](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L307)

### Command-line arguments
`export_csv <session_dir | parquet_file> [output.csv]`

- The input path is required. A directory exports every batch in it, in batch order, under one header; a file exports just that batch.
- The output path is optional and defaults to `-` (stdout). When a file is given, it is written atomically (create-new temporary file, then rename) and the tool prints how many rows and batches it exported.
- A third positional argument is rejected with the usage message instead of being silently ignored.

Argument parsing lives in `parse_cli_argv`, which has unit tests for each of these cases.

Sources: [src/bin/export_csv.rs:18-43](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/bin/export_csv.rs#L18-L43), [src/bin/export_csv.rs:60-83](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/bin/export_csv.rs#L60-L83), [src/export.rs:271-288](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/export.rs#L271-L288)

### Output: Generation Command
The utility is invoked via the Cargo build system, targeting the `export_csv` binary:

```bash
cargo run --bin export_csv -- "$SESSION_DIR" canonical.csv            # whole session
cargo run --bin export_csv -- "$SESSION_DIR/batch_1.parquet" canonical.csv  # one batch
```
Sources: [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)

## Dependencies and Environment

The utility relies on the `polars` framework for efficient Parquet reading and data manipulation, as specified in the project configuration.

```toml
[dependencies]
nvml-wrapper = { version = "0.13.0", features = ["serde"] }
tokio = { version = "1.53.1", features = ["full"] }
polars = { version = "0.55.2", features = ["parquet", "lazy"] }
```
Sources: [Cargo.toml:11-13](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml#L11-L13)

## Privacy and Path Redaction
During the export process, if errors occur (such as file access issues), the system utilizes privacy utilities to ensure that absolute paths (e.g., `/home/user/...`) are redacted to `$HOME` before being written to stderr (Sentry was removed; the whole error chain is flattened through the redactor because polars embeds absolute paths in its own error messages).
Sources: [src/privacy.rs:16-25](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L16-L25), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Summary
The Export CSV Utility is a vital transformation layer that converts comprehensive hardware telemetry into a simplified, standardized format. By projecting the full schema down to the 6 canonical columns (`CANONICAL_COLUMNS` in `gaming_telemetry::export`) and performing necessary unit conversions (mW to W), it ensures compatibility with the downstream `corinth-canal` replay ecosystem while maintaining the temporal integrity of high-frequency (200Hz) telemetry data.

### Query Helper Utility

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
