<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# DuckDB Query Integration

> **Feature-gated binary.** `query` is *not* built by default. It lives behind the `query` cargo feature, because DuckDB is taken with `bundled` (compiled from C++ source), which dominates this repo's build time and peak RAM on a workstation that is also running the game being measured. Build it only when you need ad-hoc SQL analysis:
>
> ```bash
> cargo build --release --features query --bin query
> ```


## Introduction

The DuckDB Query Integration in the Gaming Telemetry project serves as an optional utility for analyzing high-frequency GPU and CPU telemetry data stored in Parquet format. While the primary purpose of the project is to collect hardware signals for Spiking Neural Network (SNN) training, DuckDB provides a powerful SQL-based interface to query and inspect these captures without requiring complex ETL pipelines.

The integration leverages DuckDB's native ability to scan Parquet files directly, allowing developers and data scientists to perform ad-hoc analysis on the recorded "nervous system" signals of the workstation, such as power spikes, thermal throttling, and PCIe throughput.

Sources: [README.md:3-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L8), [README.md:83-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L83-L85), [Cargo.toml:16](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L16)

## Architecture and Data Flow

The telemetry system follows a pipelined approach where data flows from hardware sensors to Parquet storage, which then becomes the source for DuckDB queries.

### Data Pipeline Overview

1.  **Hardware Polling**: The system polls NVIDIA GPU metrics via NVML and CPU metrics via Linux `hwmon` and `powercap`.
2.  **Parquet Batching**: Samples are buffered (default 2000 samples) and written to Parquet files using the Polars library.
3.  **DuckDB Analysis**: The `query` binary (defined as a helper) attaches to these Parquet files to execute SQL queries.

```mermaid
flowchart TD
    subgraph Capture_Phase [Capture Phase]
        A[NVML GPU Sensors] --> D[Main Collector]
        B[hwmon CPU Temps] --> D
        C[RAPL Energy Counters] --> D
        D -->|Buffer 2000 samples| E[Parquet Writer]
    end

    subgraph Analysis_Phase [Analysis Phase]
        E -->|Output| F[(.parquet files)]
        F --> G[DuckDB Query Helper]
        G --> H[SQL Analysis Results]
    end
```
The diagram shows the transition from real-time hardware polling to persistent storage and subsequent SQL analysis.

Sources: [src/main.rs:136-137](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L137), [src/main.rs:253-280](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L253-L280), [README.md:90-92](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L90-L92), [src/cpu.rs:10-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L10-L15)

## Implementation Details

### Dependency Configuration
The integration is supported by specific dependencies in the Rust environment, primarily linking Polars (for Parquet handling) and DuckDB (with Polars support enabled).

| Dependency | Version | Features Used | Purpose |
| :--- | :--- | :--- | :--- |
| `duckdb` | 1.1 | `polars`, `bundled` | Executes SQL on Polars-compatible Parquet data |
| `polars` | 0.46 | `parquet`, `lazy` | Manages the schema and writes the batch files |

Sources: [Cargo.toml:13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L13), [Cargo.toml:16](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L16)

### Data Schema for Queries
DuckDB queries target the `gpu_telemetry_v2_batch_N.parquet` files. The schema includes both GPU and CPU metrics, as well as a `session_label` used for grouping multi-title training mixes.

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `timestamp_ms` | `Int64` | Millisecond-precision UTC timestamp |
| `session_label` | `String` | Labeled identifier for the game/session (e.g., `kcd2`) |
| `power_usage_mw` | `UInt32` | GPU power usage in milliwatts |
| `cpu_package_power_w` | `Float32` | Calculated CPU package power in Watts |
| `throttle_reasons_bitmask` | `UInt64` | Bitmask of NVIDIA performance throttle reasons |

Sources: [src/main.rs:158-177](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L158-L177), [README.md:104-106](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L104-L106)

### Query Execution
The query helper is invoked via the CLI, pointing to specific batch files. This allows for immediate verification of the captured data.

```bash

# Example invocation of the query helper
cargo run --bin query -- "$SESSION_DIR/gpu_telemetry_v2_batch_1.parquet"
```

The system ensures that paths displayed during query errors or results are redacted for privacy using the `privacy` module to prevent leaking absolute home directory paths.

Sources: [README.md:83-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L83-L85), [src/privacy.rs:17-23](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L17-L23), [src/main.rs:211-215](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L211-L215)

## Sequence of Operations

The following sequence diagram illustrates the interaction between the user, the query tool, and the underlying data storage.

```mermaid
sequenceDiagram
    participant User
    participant Query_Tool as "Query Helper (Binary)"
    participant DuckDB as "DuckDB Engine"
    participant Parquet as "Parquet Filesystem"

    User->>Query_Tool: Run query command (path to parquet)
    Query_Tool->>DuckDB: Initialize connection (Polars feature)
    DuckDB->>Parquet: Scan metadata & schema
    Parquet-->>DuckDB: Return schema
    Query_Tool->>DuckDB: Execute SQL (SELECT/GROUP BY)
    DuckDB->>Parquet: Read required columns
    Parquet-->>DuckDB: Return record batches
    DuckDB-->>Query_Tool: Return Result Set
    Query_Tool->>User: Display analyzed data (Redacted paths)
```
This diagram represents the execution flow of the `query` binary as it interfaces with DuckDB to process local Parquet batches.

Sources: [README.md:83-85](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L83-L85), [src/main.rs:179-182](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L179-L182), [src/privacy.rs:27-31](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L27-L31)

## Conclusion
DuckDB Query Integration provides a high-performance, SQL-compliant interface for the Gaming Telemetry project. By leveraging the project's Parquet-based storage architecture, it allows for sophisticated data analysis of CPU and GPU metrics while maintaining the performance and privacy standards required for neuromorphic data collection.


## Backend Systems

### Main Collector Application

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
