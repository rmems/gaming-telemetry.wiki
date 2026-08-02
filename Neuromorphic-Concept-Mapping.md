<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Neuromorphic Concept Mapping

Neuromorphic Concept Mapping in the context of the `gaming-telemetry` project refers to the systematic translation of high-frequency hardware telemetry signals into data structures suitable for Spiking Neural Network (SNN) training. The system treats GPU and CPU performance metrics as an artificial "nervous system," where specific hardware events represent excitatory or inhibitory signals that reflect computational load and environmental constraints.
Sources: [README.md:3-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L12)

The collector is designed to be game-agnostic, focusing on the hardware's response to intensive workloads rather than game-specific logic. By capturing metrics at high frequencies (defaulting to 5ms intervals), the system provides the temporal resolution necessary for neuromorphic models to learn how compute loads transition through different hardware states.
Sources: [README.md:5-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L15), [src/main.rs:252-257](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L257)

## Biological Signal Analogy

The project maps raw hardware telemetry to biological neuron behaviors. This mapping allows SNNs to process computer telemetry as if it were sensory input from a living organism.
Sources: [README.md:10-14](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L10-L14)

| Hardware Signal | Neuromorphic Mapping | Biological Equivalent |
| :--- | :--- | :--- |
| PCIe Floods | Excitatory | High-frequency input spikes |
| Power/Clock Spikes | Excitatory | Sudden activation |
| VRAM Allocation Jumps | Excitatory | State transition triggers |
| Thermal Throttle | Inhibitory | Rate limiting / Fatigue |
| Power Throttle | Inhibitory | Metabolic constraint |
| Fan Speed / VRAM Usage | State/Momentum | Homeostatic baseline |

Sources: [README.md:12-16](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L12-L16)

## Telemetry Data Model

The core of the mapping is the `GpuSample` struct, which aggregates GPU data from NVIDIA NVML and CPU data from Linux `hwmon` and `RAPL` interfaces.
Sources: [src/main.rs:135-155](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L135-L155), [src/cpu.rs:10-16](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L10-L16)

```mermaid
classDiagram
    class GpuSample {
        +DateTime timestamp
        +String session_label
        +u32 power_usage_mw
        +u32 temperature_c
        +u32 graphics_clock_mhz
        +u32 pcie_rx_kbps
        +u64 throttle_reasons
        +f32 cpu_tctl_c
        +f32 cpu_package_power_w
    }
    class CpuMonitor {
        -u64 last_energy_uj
        -Instant last_time
        +poll() (f32, f32)
        +read_ccd1() f32
    }
    GpuSample ..> CpuMonitor : derived from
```
The `GpuSample` struct defines the schema for the neuromorphic data batches.
Sources: [src/main.rs:135-155](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L135-L155), [src/cpu.rs:37-41](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L37-L41)

### GPU Metrics (NVML Integration)
The system utilizes `nvml-wrapper` to extract real-time graphics data. These metrics capture the "excitatory" state of the system.
Sources: [Cargo.toml:7](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L7), [src/main.rs:271-295](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L295)

*   **Utilization**: Captures encoder and decoder activity percentages.
*   **Throughput**: Monitors PCIe Rx/Tx throughput in kbps.
*   **Throttling**: Retrieves bitmasks for `current_throttle_reasons`, providing "inhibitory" context for the model.
Sources: [src/main.rs:281-285](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L281-L285), [src/main.rs:288-290](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L288-L290)

### CPU Metrics (Hardware Monitoring)
CPU telemetry is gathered via the `CpuMonitor`, which interacts with Linux kernel interfaces to provide thermal and energy context.
Sources: [src/cpu.rs:43-51](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L43-L51), [src/cpu.rs:105-121](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L105-L121)

*   **Temperature (k10temp)**: Reads `Tctl`, `CCD1`, and `CCD2` values from `/sys/class/hwmon`.
*   **Energy (RAPL)**: Calculates package power by measuring the delta of energy counters (in microjoules) over the time elapsed between polls.
Sources: [src/cpu.rs:55-80](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L55-L80), [src/cpu.rs:83-103](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L83-L103)

## Data Flow and Persistence

Telemetry follows a pipeline from raw hardware registers to structured Parquet batches, which are then used for SNN training or replayed via the `corinth-canal` schema.
Sources: [README.md:65-73](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L65-L73), [src/main.rs:160-200](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L160-L200)

```mermaid
flowchart TD
    HW[Hardware: GPU/CPU] --> POLL[Poll Loop: 5ms]
    POLL --> BUF[Memory Buffer: 2000 samples]
    BUF -->|Buffer Full| PQ[Parquet Writer]
    PQ --> FILE[gpu_telemetry_v2_batch_N.parquet]
    FILE --> EXP[CSV Export]
    EXP --> REPLAY[SNN Replay/Training]
```
The flow ensures high-frequency capture with async backpressure to prevent disk I/O from blocking telemetry collection.
Sources: [src/main.rs:157-158](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L157-L158), [src/main.rs:219-245](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L219-L245)

### Batch Management Logic
1.  **Buffering**: Data is collected into a `Vec<GpuSample>` with a capacity of 2000 (roughly 10 seconds of data at 5ms).
2.  **Backpressure**: The system caps outstanding asynchronous writes to 2 (defined by `MAX_IN_FLIGHT_WRITES`) to avoid unbounded memory growth if the disk is slow.
3.  **Graceful Flush**: On `Ctrl+C`, the system drains all in-flight writes and flushes the remaining buffer to disk.
Sources: [src/main.rs:157-159](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L157-L159), [src/main.rs:232-243](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L232-L243), [src/main.rs:335-343](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L335-L343)

## Configuration and Environment

Neuromorphic mapping is influenced by several runtime configurations that define the session context and collection behavior.
Sources: [README.md:27-37](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L27-L37), [src/main.rs:125-133](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L125-L133)

| Variable | Description | Default |
| :--- | :--- | :--- |
| `SESSION_LABEL` | Short ASCII tag for the workload (e.g., `cp2077`). | `""` |
| `POLL_INTERVAL_MS` | Frequency of hardware polling. | `5` |
| `AGENTOS_GIT_SHA` | Version identifier for the collector. | Derived from git |
| `HOME` | Used for path redaction in error logs. | System Env |

Sources: [src/main.rs:13-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L13-L35), [src/main.rs:125-133](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L125-L133), [src/main.rs:258-262](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L258-L262), [src/privacy.rs:17-23](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L17-L23)

### Privacy and Path Redaction
To ensure telemetry batches and error logs are portable and shareable for research, the system includes a privacy module. The `redact_personal_path` function identifies and replaces the user's `$HOME` directory path with a generic string to prevent leaking sensitive filesystem structures in logs.
Sources: [src/privacy.rs:27-32](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L27-L32), [src/main.rs:214-219](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L214-L219)

## Conclusion

Neuromorphic Concept Mapping provides the infrastructure to transform raw, noisy computer hardware metrics into a structured temporal stream that mimics biological sensory data. By mapping hardware bottlenecks to inhibitory signals and compute throughput to excitatory signals, the system enables the training of SNNs that can perceive and react to hardware state changes in real-time.
Sources: [README.md:1-16](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L16), [src/main.rs:325-334](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L325-L334)

### Polling Loop Design

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
