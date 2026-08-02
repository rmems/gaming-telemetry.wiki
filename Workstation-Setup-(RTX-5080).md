<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Workstation Setup (RTX 5080)

The Workstation Setup for the Gaming Telemetry project focuses on high-frequency data collection optimized for NVIDIA RTX 50-series GPUs (specifically the **RTX 5080**) and Linux-based systems. The system acts as a neuromorphic data collector, gathering GPU and CPU signals to map an artificial "nervous system" for Spiking Neural Network (SNN) training. It captures hardware metrics such as power spikes, clock speeds, and thermal throttle bitmasks while remaining game-agnostic.

Sources: [README.md:3-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L8), [README.md:44-45](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L44-L45)

## System Prerequisites and Environment

The collector is designed to run on Linux (developed on Fedora) and requires NVIDIA hardware with NVML support. For optimal performance and data fidelity, an RTX 50-series GPU is preferred. The software is built using the Rust toolchain.

### Required Software Components
*   **Operating System**: Linux (Fedora recommended).
*   **Drivers**: NVIDIA drivers with NVML (NVIDIA Management Library) support.
*   **Build System**: Rust / Cargo.
*   **Kernel Interfaces**: Access to `/sys/class/hwmon` (k10temp) and `/sys/class/powercap` (RAPL) for CPU monitoring.

Sources: [README.md:43-46](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L43-L46), [src/cpu.rs:113-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L113-L138)

## Data Collection Architecture

The system utilizes a high-frequency polling loop, defaulting to a **5ms interval**. It aggregates data from two primary hardware interfaces: NVML for GPU metrics and Linux system files for CPU metrics.

### Hardware Interface Flow

```mermaid
flowchart TD
    subgraph Workstation[Workstation Hardware]
        GPU[NVIDIA RTX 5080]
        CPU[AMD/Intel CPU]
    end

    subgraph Interfaces[System Interfaces]
        NVML[NVML Wrapper]
        HWMON[k10temp /hwmon]
        RAPL[Powercap /energy_uj]
    end

    subgraph Collector[Gaming Telemetry Collector]
        LOOP[Polling Loop - 5ms]
        BUFF[Memory Buffer]
        PARQ[Parquet Writer]
    end

    GPU --> NVML
    CPU --> HWMON
    CPU --> RAPL
    NVML --> LOOP
    HWMON --> LOOP
    RAPL --> LOOP
    LOOP --> BUFF
    BUFF -->|Batch Size 2000| PARQ
    PARQ -->|Async Write| Disk[Parquet Files]
```
The diagram shows how the collector pulls data from various hardware interfaces into a buffered polling loop before writing to disk.
Sources: [src/main.rs:240-265](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L240-L265), [src/cpu.rs:32-40](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L32-L40)

## Configuration and Session Management

Workstation setup involves defining session labels and polling intervals via environment variables. This ensures that telemetry data is correctly categorized for neuromorphic training.

### Environment Variables

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `SESSION_LABEL` | String | (empty) | A sanitized ASCII label identifying the game or workload (e.g., `kcd2`, `cp2077`). |
| `POLL_INTERVAL_MS` | Integer | 5 | Frequency of hardware sensor polling in milliseconds. |
| `SENTRY_AUTH_TOKEN` | String | (empty) | Optional token for error reporting and telemetry monitoring. |

Sources: [src/main.rs:107-111](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L107-L111), [src/main.rs:246-250](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L246-L250), [README.md:58-65](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L58-L65)

### Session Labeling Logic
Labels are sanitized to include only alphanumeric characters, underscores, dashes, or dots, with a maximum length of 64 characters. If multiple labels are provided, the system prioritizes CLI-style inputs (in tests) over environment variables.

Sources: [src/main.rs:94-111](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L94-L111)

## GPU Telemetry Implementation

The collector targets the first available GPU (index 0) and captures a wide array of metrics categorized by their role in a neuromorphic "nervous system."

### Captured GPU Metrics
*   **Excitatory Signals**: PCIe Rx/Tx throughput, power usage (mW), and graphics/memory clock spikes.
*   **Inhibitory Signals**: Thermal and power throttle bitmasks (retrieved via `current_throttle_reasons`).
*   **State Signals**: Fan speed percentage and VRAM (Memory) allocation jumps.

Sources: [README.md:10-14](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L10-L14), [src/main.rs:271-286](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L286)

## CPU Telemetry Integration

For AMD and Intel CPUs, the system tracks temperatures and package power using a time-delta calculation to ensure accuracy.

### CPU Monitoring Logic
The `CpuMonitor` struct discovers system paths for temperature (`k10temp`) and energy consumption (`RAPL`). It calculates package power by measuring the change in energy over the time elapsed between polls.

```mermaid
sequenceDiagram
    participant CM as CpuMonitor
    participant SYS as Linux /sys/class
    Note over CM: Initialization
    CM->>SYS: Discover k10temp path
    CM->>SYS: Discover RAPL path
    CM->>SYS: Read initial energy_uj
    loop Every 5ms
        CM->>SYS: Read temp1_input (Tctl)
        CM->>SYS: Read current energy_uj
        Note over CM: Power = (Energy Delta) / (Time Delta)
        CM-->>CM: Update last_energy & last_time
    end
```
The sequence diagram illustrates the discovery and periodic polling of CPU metrics via the Linux filesystem.
Sources: [src/cpu.rs:22-54](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L22-L54), [src/cpu.rs:113-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L113-L138)

## Data Storage and Safety

Telemetry data is stored in Parquet format using the `polars` library. The system uses a buffering strategy to minimize disk I/O impact on game performance.

### Storage Constraints
*   **Buffer Size**: 2000 samples (approximately 10 seconds of data at 5ms intervals).
*   **Concurrency**: A maximum of 2 in-flight async Parquet writes are allowed to provide backpressure and prevent unbounded memory usage if disk I/O is slow.
*   **Privacy**: Personal paths (like `$HOME`) are automatically redacted from logs and errors.

Sources: [src/main.rs:141-143](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L141-L143), [src/privacy.rs:21-30](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L21-L30)

### Parquet Schema (v2)
| Column | Type | Unit/Notes |
| :--- | :--- | :--- |
| `timestamp_ms` | i64 | UTC Milliseconds |
| `session_label` | String | Game identifier |
| `power_usage_mw` | u32 | Milliwatts |
| `temperature_c` | u32 | Celsius |
| `pcie_rx_kbps` | u32 | Kilobits per second |
| `cpu_package_power_w`| f32 | Watts |

Sources: [src/main.rs:175-195](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L175-L195)

## Conclusion
The RTX 5080 workstation setup for Gaming Telemetry is a specialized environment designed for high-fidelity hardware observation. By leveraging NVML and Linux-specific CPU sensors, the system provides the granular data required for training neuromorphic models, ensuring that all compute-intensive signals are captured with minimal overhead and high technical accuracy.

Sources: [README.md:3-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L8), [src/main.rs:320-330](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L320-L330)

### Troubleshooting Collection Issues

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
