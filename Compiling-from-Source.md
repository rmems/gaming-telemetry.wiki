<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Compiling from Source

The **Gaming Telemetry** project is a high-frequency GPU and CPU data collector designed for Linux environments. Compiling from source allows developers and operators to build the `gaming-telemetry` binary, as well as auxiliary tools like `export_csv` and `query`, directly from the Rust codebase. This process ensures the collector is optimized for the local architecture, specifically targeting NVIDIA RTX 50-series GPUs and Linux-based CPU sensors.

The build system utilizes `Cargo`, Rust's package manager and build tool, to handle dependencies such as `nvml-wrapper` for GPU metrics, `polars` for Parquet data handling, and `tokio` for asynchronous task management. The resulting binaries are game-agnostic and focus on capturing telemetry for Spiking Neural Network (SNN) training.

Sources: [README.md:3-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L8), [Cargo.toml:1-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L1-L18), [src/main.rs:242-258](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L242-L258)

## Build Prerequisites and Environment

Before compiling, the system must meet specific hardware and software requirements. The project is developed and tested on Fedora Linux.

### Software Requirements
*   **Rust Toolchain**: The project requires Rust and Cargo (Edition 2021).
*   **NVIDIA Drivers**: Must include NVML (NVIDIA Management Library) support.
*   **Linux Kernel Interfaces**: Requires access to `/sys/class/hwmon` for CPU temperatures and `/sys/class/powercap` for RAPL energy counters.

### Core Dependencies
| Dependency | Purpose | Version |
| :--- | :--- | :--- |
| `nvml-wrapper` | NVIDIA GPU telemetry | 0.12 |
| `tokio` | Async runtime and signal handling | 1.0 |
| `polars` | Parquet file writing and data manipulation | 0.46 |
| `duckdb` | OLAP query support for telemetry analysis | 1.1 |
| `sentry` | Error tracking and crash reporting | 0.48 |

Sources: [README.md:31-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L31-L35), [Cargo.toml:10-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L10-L18), [src/cpu.rs:88-112](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L88-L112)

## Compilation Process

The compilation process is managed through Cargo. The primary binary is `gaming-telemetry`, but the project also includes secondary binaries for data export and querying.

### Building the Main Collector
To build the release version of the collector:
```bash
cargo build --release --bin gaming-telemetry
```

### Build-time Metadata Resolution
During compilation and execution, the system attempts to resolve versioning information to aid in telemetry labeling and Sentry reporting. The `git_sha()` function retrieves the local Git commit hash, preferring environment variables provided by CI/CD pipelines.

```mermaid
flowchart TD
    Start[Resolve Build Metadata] --> CheckEnv{AGENTOS_GIT_SHA set?}
    CheckEnv -- Yes --> ReturnEnv[Return Env Value]
    CheckEnv -- No --> RunGit[Execute: git rev-parse --short HEAD]
    RunGit --> Success{Success?}
    Success -- Yes --> ReturnGit[Return Git SHA]
    Success -- No --> ReturnUnknown[Return 'unknown']
```

Sources: [src/main.rs:18-38](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L18-L38), [README.md:43-45](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L43-L45)

## Build Configuration and Binaries

The workspace contains multiple entry points defined in `src/main.rs` and referenced via Cargo commands.

### Binary Targets
1.  **gaming-telemetry**: The main daemon that polls GPU/CPU sensors every 5ms (default) and writes Parquet batches.
2.  **export_csv**: A utility to convert Parquet batches into a canonical 5-column CSV format for the `corinth-canal` replay system.
3.  **query**: A DuckDB-powered helper for analyzing captured telemetry files.

### Feature Configuration
The `Cargo.toml` file enables specific features for performance and functionality:
*   **Polars**: Enabled with `parquet` and `lazy` features for efficient batch writing.
*   **Tokio**: Enabled with `full` features to support multi-threaded task spawning for I/O backpressure management.
*   **Sentry**: Configured with `backtrace` and `tokio` transport for robust error reporting during data capture.

Sources: [Cargo.toml:10-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L10-L18), [README.md:55-75](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L55-L75), [src/main.rs:136-160](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L160)

## System Architecture and Module Structure

When compiling, the compiler links several internal modules that handle specific telemetry domains.

```mermaid
classDiagram
    class Main {
        +resolve_session_label()
        +init_sentry()
        +write_to_parquet()
    }
    class CpuMonitor {
        +poll()
        +read_tctl()
        +read_ccd1()
        +read_ccd2()
    }
    class Privacy {
        +redact_home()
        +redact_personal_path()
    }
    Main --> CpuMonitor : Polls CPU Stats
    Main --> Privacy : Redacts log paths
```

### Module Responsibilities
*   **src/main.rs**: Orchestrates the async loop, handles NVIDIA NVML calls, and manages the Parquet write buffer.
*   **src/cpu.rs**: Discovers system paths for `k10temp` and RAPL counters to calculate package power via time-delta measurement.
*   **src/privacy.rs**: Provides utilities to redact personal home directories from logs and telemetry to ensure operator privacy.

Sources: [src/main.rs:1-17](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L1-L17), [src/cpu.rs:1-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L1-L15), [src/privacy.rs:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L10)

## Summary

Compiling `gaming-telemetry` from source produces a highly specialized tool for neuromorphic data collection. By leveraging the Rust ecosystem, the project ensures memory safety and high-performance asynchronous execution, which is critical for the default 5ms polling interval. The build process integrates local hardware sensor discovery and automated version tracking, providing a robust pipeline from raw hardware signals to structured Parquet datasets.

Sources: [README.md:1-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L25), [src/main.rs:260-275](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L275)

### Execution Context & Permissions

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
