<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# RAPL Energy Metrics

The **RAPL Energy Metrics** system in the `gaming-telemetry` project is responsible for capturing high-frequency CPU power consumption and thermal data from Linux-based systems. It utilizes the Running Average Power Limit (RAPL) interface via the Linux `powercap` framework to calculate real-time wattage by measuring energy deltas over specific time intervals. This data serves as a critical component of the "excitatory" signals used for neuromorphic / SNN training, mapping compute load to power spikes.

Sources: [src/cpu.rs:1-4](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L1-L4), [README.md:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L10)

## Architecture and Data Flow

The telemetry system follows a polling architecture where the `CpuMonitor` struct interfaces with the Linux filesystem to read raw hardware counters. These counters are processed into human-readable metrics (Watts and Celsius) before being aggregated into `GpuSample` structures for batch storage.

### Data Acquisition Flow

The following diagram illustrates how raw energy counters and temperature readings are transformed into telemetry metrics:

```mermaid
flowchart TD
    subgraph Hardware_Interface [Linux Sysfs Interface]
        RAPL[/sys/class/powercap/.../energy_uj]
        HWMON[/sys/class/hwmon/hwmonX/tempX_input]
    end

    subgraph Monitor_Logic [CpuMonitor]
        Discovery[Path Discovery]
        Delta[Energy Delta Calc]
        Convert[Milli-Units Conversion]
    end

    subgraph Aggregator [Main Loop]
        Buffer[Sample Buffer]
        Parquet[Parquet Batch Write]
    end

    RAPL --> Discovery
    HWMON --> Discovery
    Discovery --> Delta
    Discovery --> Convert
    Delta --> |cpu_package_power_w| Buffer
    Convert --> |cpu_tctl_c| Buffer
    Buffer --> |2000 samples| Parquet
```
The flow starts with system discovery of appropriate sysfs paths, followed by periodic polling to calculate deltas and unit conversions.
Sources: [src/cpu.rs:17-48](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L17-L48), [src/main.rs:271-300](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L300)

## Implementation Details

### The `CpuMonitor` Struct
The `CpuMonitor` is the primary interface for CPU telemetry. It maintains state between polls to calculate power based on the change in energy over time.

| Field | Type | Description |
| :--- | :--- | :--- |
| `last_energy_uj` | `u64` | The energy reading from the previous poll in microjoules. |
| `last_time` | `Instant` | The timestamp of the previous poll. |
| `k10temp_base_path` | `Option<PathBuf>` | Path to the k10temp hwmon directory for AMD CPUs. |
| `rapl_path` | `Option<PathBuf>` | Path to the specific RAPL `energy_uj` file. |

Sources: [src/cpu.rs:10-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L10-L15)

### Energy Delta Calculation
Power is not read as a static value but is derived from the energy counter (`energy_uj`). The system calculates the difference between the current energy reading and the previous reading, divided by the elapsed time.

```rust
let delta_uj = current_energy - self.last_energy_uj;
let power_w = (delta_uj as f32 / 1_000_000.0) / elapsed_sec;
```
Sources: [src/cpu.rs:77-80](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L80)

### Thermal Monitoring
Temperature monitoring focuses on the `Tctl` (Control Temperature) and specific CCD (Core Complex Die) temperatures for modern CPU architectures.

| Metric | Source Path | Description |
| :--- | :--- | :--- |
| `cpu_tctl_c` | `temp1_input` | Package-level control temperature. |
| `cpu_ccd1_c` | `temp3_input` | Temperature for first CCD. |
| `cpu_ccd2_c` | `temp4_input` | Temperature for second CCD. |

Sources: [src/cpu.rs:43-70](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L43-L70)

## Sysfs Path Discovery

The system dynamically discovers hardware sensor paths to remain compatible across different Linux kernel versions and CPU vendors.

### RAPL Path Priorities
The monitor checks the following paths in order of preference:
1. `/sys/class/powercap/amd-energy:0/energy_uj`
2. `/sys/class/powercap/intel-rapl:0/energy_uj`
3. `/sys/class/powercap/intel-rapl/intel-rapl:0/energy_uj`

Sources: [src/cpu.rs:107-118](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L107-L118)

### hwmon Discovery
For temperatures, the monitor searches `/sys/class/hwmon` for a directory where the `name` file contains the string `k10temp`.
Sources: [src/cpu.rs:94-104](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L94-L104)

## Metric Integration

The CPU metrics are integrated into the global `GpuSample` struct (despite the name, it covers full workstation telemetry) and subsequently written to Parquet files using the `polars` library.

### Sequence of Telemetry Capture
The main loop orchestrates the collection of both GPU (via NVML) and CPU (via RAPL/hwmon) metrics.

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant CPU as CpuMonitor
    participant NVML as NVML Wrapper
    participant Data as GpuSample

    loop Every 5ms
        Main->>NVML: device.power_usage()
        Main->>CPU: poll() (Tctl & Power)
        CPU->>CPU: Calculate Delta (uJ / sec)
        CPU-->>Main: (tctl_c, power_w)
        Main->>CPU: read_ccd1() / read_ccd2()
        Main->>Data: Construct GpuSample
    end
```
Sources: [src/main.rs:271-294](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L271-L294), [src/cpu.rs:37-41](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L37-L41)

## Conclusion

RAPL Energy Metrics provide a high-fidelity view of CPU power dynamics by leveraging the Linux powercap interface. By combining energy delta calculations with multi-die thermal monitoring, the `gaming-telemetry` project captures the necessary "excitatory" signals for neuromorphic model training, ensuring that compute load movements are accurately reflected in the captured data batches.

Sources: [README.md:5-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L15), [src/cpu.rs:1-4](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L1-L4)

### Session Labeling System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
