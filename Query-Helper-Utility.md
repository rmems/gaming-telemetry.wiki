<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Query Helper Utility

> **Feature-gated binary.** `query` is *not* built by default. It lives behind the `query` cargo feature, because DuckDB is taken with `bundled` (compiled from C++ source), which dominates this repo's build time and peak RAM on a workstation that is also running the game being measured. Build it only when you need ad-hoc SQL analysis:
>
> ```bash
> cargo build --release --features query --bin query
> ```


The Query Helper Utility is an optional tool within the `gaming-telemetry` project designed to facilitate data analysis of captured hardware metrics. It leverages DuckDB to provide a mechanism for querying high-frequency GPU and CPU telemetry data stored in Parquet batches. This utility serves as a bridge between the raw neuromorphic data collection and the analysis required for Spiking Neural Network (SNN) training.

Sources: [README.md:1-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L12), [README.md:73-75](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L73-L75)

## Architecture and Integration

The utility operates on the output of the telemetry collector. The collector gathers data from NVIDIA NVML and Linux CPU sensors, then persists this data into Parquet files. The Query Helper interacts with these files using the `duckdb` crate, which supports Polars integration for efficient data processing.

The following diagram illustrates the data flow from hardware sensors through the collector to the query utility:

```mermaid
flowchart TD
    subgraph Hardware_Sensors
        NVML[NVIDIA NVML]
        HWMON[Linux hwmon/RAPL]
    end

    subgraph Collector_Module
        MAIN[main.rs]
        CPU[cpu.rs]
        PRIV[privacy.rs]
    end

    subgraph Storage
        PQ[Parquet Batches]
    end

    subgraph Analysis_Tools
        QH[Query Helper Utility]
        EX[Export CSV Utility]
    end

    NVML --> MAIN
    HWMON --> CPU
    CPU --> MAIN
    MAIN -- "Redacts Paths" --> PRIV
    MAIN -- "Writes Batches" --> PQ
    PQ -- "Source Data" --> QH
    PQ -- "Source Data" --> EX
```
The diagram shows how the collector (main.rs) aggregates hardware data and writes it to Parquet, which then serves as the input for the Query Helper.
Sources: [src/main.rs:200-240](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L200-L240), [src/cpu.rs:35-45](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L35-L45), [README.md:80-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L80-L85), [Cargo.toml:15-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L15-L18)

## Data Schema for Queries

Queries performed via the utility target the `gpu_telemetry_v2` schema. This schema includes excitatory signals (spikes in power/clock), inhibitory signals (throttle bitmasks), and state signals (VRAM and fan speeds).

### Telemetry Fields
| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp_ms` | `i64` | UTC timestamp in milliseconds |
| `session_label` | `String` | Labeled identifier for the specific game session |
| `power_usage_mw` | `u32` | GPU power consumption in milliwatts |
| `temperature_c` | `u32` | GPU core temperature in Celsius |
| `graphics_clock_mhz` | `u32` | GPU graphics clock frequency |
| `pstate` | `u32` | Performance state (0-15) |
| `throttle_reasons_bitmask` | `u64` | Bitmask for power/thermal throttling reasons |
| `cpu_tctl_c` | `f32` | CPU Tctl (Package) temperature |
| `cpu_package_power_w` | `f32` | CPU power calculated via RAPL energy deltas |

Sources: [src/main.rs:136-160](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L160), [README.md:31-41](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L31-L41), [src/cpu.rs:88-105](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L88-L105)

## Usage and Operations

The Query Helper is executed as a separate binary target within the Rust workspace. It requires the path to a specific Parquet batch file as a command-line argument.

```bash
cargo run --bin query -- "$SESSION_DIR/gpu_telemetry_v2_batch_1.parquet"
```
Sources: [README.md:73-75](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L73-L75)

### Path Redaction in Query Output
To ensure privacy when displaying query results or error logs, the utility utilizes a redaction helper. This prevents absolute home directory paths from being leaked in the console output.

```rust
pub fn redact_personal_path(path: &str) -> String {
    let redacted = redact_home(path);
    redacted
}
```
Sources: [src/privacy.rs:22-27](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L22-L27)

## Dependencies
The Query Helper relies on the following key dependencies defined in the project configuration:
*   **duckdb**: Version 1.1 with `polars` and `bundled` features for SQL execution on Parquet files.
*   **polars**: Version 0.46 with `parquet` and `lazy` features for data frame handling.
*   **anyhow**: For flexible error reporting during query execution.

Sources: [Cargo.toml:12-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L12-L18)

## Summary
The Query Helper Utility provides a technical interface for developers to inspect the high-frequency telemetry data required for SNN training. By utilizing DuckDB and Polars, it allows for complex SQL-based analysis of the neuromorphic signal batches captured during gaming sessions, while maintaining privacy through path redaction.

Sources: [README.md:5-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L10), [src/privacy.rs:1-5](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L5)


## Model Integration

### Neuromorphic SNN Training Use Case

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
