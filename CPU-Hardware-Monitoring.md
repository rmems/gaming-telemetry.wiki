<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

On Windows, the [capture bundle](Windows-Capture-Bundle) ships the LibreHardwareMonitor sidecar. Install PawnIO once and run elevated for sensor readings.

# CPU Hardware Monitoring

## Introduction
The CPU Hardware Monitoring system is a core component of the Gaming Telemetry project, designed to capture high-frequency performance data for Spiking Neural Network (SNN) training. It specifically targets Linux-based systems, leveraging kernel interfaces to extract thermal and power metrics from AMD and Intel processors. Within the broader project, these signals serve as "excitatory" and "state" inputs, mapping to an artificial nervous system that correlates compute load with hardware behavior.

The monitoring logic is encapsulated in the `CpuMonitor` structure, which interfaces with the Linux `hwmon` subsystem for temperatures and the `powercap` (RAPL) interface for energy consumption. This telemetry is combined with GPU data and written to Parquet batches for later analysis or export to canonical CSV formats.

Sources: [src/cpu.rs:1-8](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L1-L8), [README.md:3-17](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L3-L17), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## System Architecture and Data Flow

The CPU monitoring architecture relies on file-system discovery within the `/sys` directory to locate relevant hardware sensors. It follows a polling pattern where data is sampled at a configurable interval (defaulting to 5ms) and stored in an in-memory buffer before being flushed to persistent storage.

### Component Interaction
The following diagram illustrates the relationship between the `CpuMonitor`, the Linux kernel interfaces, and the main telemetry loop.

```mermaid
flowchart TD
    Main[main.rs Loop] --> Poll[CpuMonitor::poll]
    Poll --> Temp[Read Temperature]
    Poll --> Power[Read Power Delta]
    
    subgraph Linux_Kernel [Linux Sysfs Interfaces]
        HWMON[/sys/class/hwmon/k10temp/]
        RAPL[/sys/class/powercap/*-energy/]
    end
    
    Temp --> HWMON
    Power --> RAPL
    
    Main --> Buffer[GpuSample Buffer]
    Buffer --> Parquet[Parquet Batch Writer]
```
The system discovers paths at initialization and performs stateless or delta-based reads during each poll cycle.
Sources: [src/cpu.rs:21-46](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L21-L46), [src/main.rs:313-357](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L313-L357)

## Thermal Monitoring

Thermal telemetry is acquired through the `k10temp` driver (for AMD systems) via the `hwmon` class. The system specifically seeks the `temp1_input` file for the Tctl (package) temperature and optionally reads CCD-specific temperatures if available.

### Temperature Metrics
| Metric | Sysfs Source | Description |
| :--- | :--- | :--- |
| `tctl_c` | `temp1_input` | Package/Control temperature in Celsius |
| `ccd1_c` | `temp3_input` | Core Complex Die 1 temperature (AMD specific) |
| `ccd2_c` | `temp4_input` | Core Complex Die 2 temperature (AMD specific) |

The system automatically converts the raw millicelsius values provided by the kernel into standard Celsius floats.
Sources: [src/cpu.rs:48-77](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L48-L77), [src/cpu.rs:125-135](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L125-L135)

## Power Consumption (RAPL)

The system calculates CPU package power by measuring the delta in energy consumption over a specific time interval. It utilizes the Running Average Power Limit (RAPL) interface provided by the Linux `powercap` subsystem.

### Calculation Logic
Because the kernel provides a cumulative energy counter in microjoules (`energy_uj`), the `CpuMonitor` must track the previous energy reading and the time of the last poll.

```mermaid
sequenceDiagram
    participant CM as CpuMonitor
    participant Sys as /sys/class/powercap/
    
    Note over CM: Last Energy: E1, Last Time: T1
    CM->>Sys: Read current energy (E2)
    Note right of CM: Current Time: T2
    CM->>CM: Delta Energy = E2 - E1
    CM->>CM: Elapsed Time = T2 - T1
    CM->>CM: Power (W) = (Delta / 1,000,000) / Elapsed
    Note over CM: Update E1=E2, T1=T2
```

The system attempts to discover the RAPL path across several known locations, supporting both AMD (`amd-energy`) and Intel (`intel-rapl`) implementations.
Sources: [src/cpu.rs:79-101](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L79-L101), [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)

## Data Structure and Storage

CPU metrics are integrated into the `GpuSample` struct and subsequently serialized into Parquet files. This integration allows for time-synchronized analysis of both CPU and GPU performance.

### Data Model Fields
The following fields in the telemetry output are derived from the CPU monitoring module:

| Field | Type | Unit | Source File |
| :--- | :--- | :--- | :--- |
| `cpu_tctl_c` | `f32` | Celsius | [src/main.rs:36](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L36) |
| `cpu_ccd1_c` | `f32` | Celsius | [src/main.rs:37](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L37) |
| `cpu_ccd2_c` | `f32` | Celsius | [src/main.rs:38](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L38) |
| `cpu_package_power_w` | `f32` | Watts | [src/main.rs:39](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L39) |

Telemetry is batched into groups of 2,000 samples (approximately 10 seconds of data at default settings) before being written to disk using the Polars library.
Sources: [src/main.rs:189-198](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L189-L198), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Configuration and Privacy

Hardware monitoring behavior can be influenced by environment variables, and error reporting writes to stderr with path redaction to protect user privacy (Sentry was removed).

*   **Polling Interval**: Controlled via `POLL_INTERVAL_MS` (default is 5ms).
*   **Path Redaction**: Any errors encountered during file operations (e.g., permission issues reading `/sys`) are passed through `privacy::redact_personal_path` to ensure absolute home directory paths are not leaked to logs.
*   **Session Labeling**: Each batch of CPU data is tagged with a `SESSION_LABEL` to identify the specific game or workload being monitored.

Sources: [src/main.rs:313-322](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L313-L322), [src/privacy.rs:23-28](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L23-L28), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Summary
The CPU Hardware Monitoring system provides high-fidelity, high-frequency telemetry necessary for SNN training. By interfacing directly with Linux kernel thermal and powercap subsystems, it captures the physical state of the processor (Tctl, CCD temps, and Package Power) alongside GPU metrics. The use of time-delta energy calculations ensures accurate power reporting even at 5ms polling intervals, while the integration with the project's Parquet-based storage pipeline enables efficient data management for large-scale machine learning workloads.

### RAPL Energy Metrics

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
