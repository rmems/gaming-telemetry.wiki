<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Prerequisites & System Requirements

The Gaming Telemetry collector is a specialized tool designed for high-frequency hardware data acquisition, specifically optimized for Linux environments and NVIDIA hardware. It functions as a neuromorphic data collector, gathering metrics across GPU and CPU subsystems to facilitate Spiking Neural Network (SNN) training.

This page outlines the specific software dependencies, hardware interfaces, and environmental configurations required to operate the collector successfully.

Sources: [README.md:1-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L8), [src/main.rs:252-258](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L258)

## Software Dependencies

The project is built using the Rust programming language (2024 edition) and relies on several external libraries and system interfaces for telemetry acquisition and data serialization.

### Core Build and Runtime Requirements
- **Language**: Rust / Cargo (Edition 2024), MSRV **1.98.0** (pinned in `Cargo.toml` `rust-version`, `rust-toolchain.toml` `channel`, and the CI toolchain matrix — a CI guard fails if the three drift)
- **Operating System**: Linux (developed and tested on Fedora)
- **Async Runtime**: Tokio (with full features enabled)
- **Data Serialization**: Polars (utilizing Parquet and Lazy features)

Sources: [README.md:32-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L32-L35), [Cargo.toml:1-17](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L1-L17)

### Key Libraries
| Dependency | Version | Purpose |
| :--- | :--- | :--- |
| `nvml-wrapper` | 0.13.0 | Rust bindings for NVIDIA Management Library (NVML) |
| `polars` | 0.55.2 | High-performance data manipulation and Parquet writing |
| `tokio` | 1.53.1 | Asynchronous runtime for polling and I/O tasks |
| `duckdb` | 1.10505.0 | Embedded database for querying telemetry batches (optional `query` feature only; default build omits it) |

Sentry was **removed** from the project (error tracking is now plain stderr with path redaction).

Sources: [Cargo.toml:10-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L10-L18)

## Hardware & Driver Requirements

The collector interfaces directly with hardware sensors via system drivers. Specific hardware vendors and driver features are mandatory for successful telemetry capture.

### GPU Requirements (NVIDIA)
The system requires an NVIDIA GPU supported by the NVIDIA Management Library (NVML). While the collector is optimized for the **RTX 5080** and 50-series hardware, it is generally compatible with modern NVIDIA cards.
- **NVML**: Must be installed and accessible.
- **Features**: Support for power usage, temperature, graphics/memory clocks, and PCIe throughput monitoring.

Sources: [README.md:4-6](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L4-L6), [src/main.rs:260-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L261)

### CPU Requirements (Linux Sysfs)
CPU telemetry relies on specific Linux kernel modules and sysfs interfaces.
- **AMD CPUs**: Requires `k10temp` (hwmon) and `amd-energy` (powercap) drivers.
- **Intel CPUs**: Requires `intel-rapl` (powercap) driver.
- **Interfaces**: Access to `/sys/class/hwmon` and `/sys/class/powercap` is required.

Sources: [src/cpu.rs:1-6](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L1-L6), [src/cpu.rs:108-135](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L108-L135)

The following diagram illustrates how the system discovers hardware interfaces during initialization:

```mermaid
flowchart TD
    Start[Init Collector] --> NVML[Init NVML]
    NVML --> GPU[Target GPU Index 0]
    Start --> CPU[Init CpuMonitor]
    CPU --> HWMON{Search /sys/class/hwmon}
    HWMON -- "name == k10temp" --> K10[Assign k10temp_base_path]
    HWMON -- "not found" --> NO_K10[Temp telemetry disabled]
    CPU --> RAPL{Search /sys/class/powercap}
    RAPL -- "energy_uj exists" --> ENERGY[Assign rapl_path]
    RAPL -- "not found" --> NO_POWER[Power telemetry disabled]
```
The diagram shows the parallel discovery process for NVIDIA GPU interfaces via NVML and CPU thermal/power interfaces via the Linux filesystem.

Sources: [src/main.rs:252-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L261), [src/cpu.rs:24-40](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L24-L40), [src/cpu.rs:108-135](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L108-L135)

## System Permissions & Environment

Proper environmental configuration is necessary for session labeling and optimal data throughput.

### Environment Variables
| Variable | Default | Description |
| :--- | :--- | :--- |
| `SESSION_LABEL` | N/A | Identifier for the current data capture session (e.g., `cp2077`) |
| `POLL_INTERVAL_MS` | 5 | Time between telemetry samples in milliseconds |

| `AGENTOS_GIT_SHA` | local git | Manual override for version tracking in telemetry metadata |

Sources: [src/main.rs:105-110](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L105-L110), [src/main.rs:263-267](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L263-L267), [src/main.rs:64-70](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L64-L70)

### Security and Privacy Considerations
The collector is designed to be non-intrusive. It does **not** require access to:
- Steam libraries or Proton prefixes
- Mod scanners or game installation directories
- Home directory walking (absolute paths are redacted in logs)

Sources: [README.md:15-18](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L15-L18), [src/privacy.rs:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L10)

### Data Flow and Backpressure
The system architecture imposes requirements on disk I/O performance. If the disk cannot keep up with the default 5ms polling rate, the system implements backpressure.

```mermaid
sequenceDiagram
    participant Poll as Main Loop (Tick)
    participant Buff as Sample Buffer
    participant Disk as Parquet Writer
    
    Poll->>Buff: Push Sample (Every 5ms)
    Note over Buff: Buffer Size = 2000
    alt Buffer Full
        Buff->>Disk: Spawn Async Write Task
        Note over Disk: MAX_IN_FLIGHT_WRITES = 2
        alt Too Many Writes In-Flight
            Disk--xPoll: Trigger Backpressure (Wait)
            Poll->>Poll: Skip Missed Ticks
        end
    end
```
The sequence diagram demonstrates the relationship between the high-frequency polling interval and the asynchronous batch-writing mechanism.

Sources: [src/main.rs:142-144](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L142-L144), [src/main.rs:271-274](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L274), [src/main.rs:326-340](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L326-L340)

## Summary
To run the Gaming Telemetry collector, a user must have a Linux-based system equipped with an NVIDIA GPU and a modern CPU with kernel support for `hwmon` or `powercap`. The runtime environment must be configured with at least a `SESSION_LABEL` to ensure data integrity during neuromorphic training sessions.

Sources: [README.md:32-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L32-L35), [src/main.rs:260-267](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L267)

### Quick Start Guide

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
