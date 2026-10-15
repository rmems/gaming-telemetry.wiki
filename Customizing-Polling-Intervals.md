<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Customizing Polling Intervals

The gaming-telemetry collector is designed for high-frequency hardware telemetry capture, specifically optimized for Spiking Neural Network (SNN) training. The polling interval determines the temporal resolution of the captured GPU and CPU signals, such as power usage, clock speeds, and thermal data.

By default, the system operates at a high-frequency **5 ms** interval to capture rapid transients in compute load. This behavior is customizable via environment variables, allowing operators to balance data granularity against storage overhead and system performance.
Sources: [README.md:9-14](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L9-L14), [src/main.rs:237-247](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L247)

## Polling Configuration

The polling interval is resolved at runtime during the application startup. The system prioritizes user-defined environment variables before falling back to its internal defaults.

### Configuration Variable
| Variable | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `POLL_INTERVAL_MS` | Unsigned Integer (u64) | `5` | The delay in milliseconds between telemetry collection ticks. |

Sources: [README.md:2](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L2), [src/main.rs:237-247](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L247)

### Runtime Resolution Logic
The application uses the `tokio::time::interval` utility to manage the sampling cadence. During initialization, the `POLL_INTERVAL_MS` environment variable is parsed. If the variable is missing or contains an invalid value, the collector defaults to 5 milliseconds.

```mermaid
flowchart TD
    Start[Start Application] --> CheckEnv{Check POLL_INTERVAL_MS}
    CheckEnv -- "Exists & Valid" --> SetCustom[Set custom interval]
    CheckEnv -- "Missing/Invalid" --> SetDefault[Set 5ms default]
    SetCustom --> InitInterval[Initialize tokio::time::interval]
    SetDefault --> InitInterval
    InitInterval --> Loop[Start Collection Loop]
```
The diagram shows the logic path for determining the sampling frequency during the initialization phase.
Sources: [src/main.rs:237-247](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L247)

## Impact on Buffering and Persistence

The polling interval directly impacts how quickly the internal data buffer fills. The system utilizes a fixed-size buffer that triggers a Parquet write once full.

### Buffer Mechanics
- **Buffer Size**: Fixed at 2000 samples.
- **Temporal Coverage**: At the default 5ms interval, a single buffer covers approximately **10 seconds** of telemetry data.
- **Write Backpressure**: The system caps outstanding asynchronous Parquet writes to 2 batches to prevent unbounded memory growth if disk I/O is slow.

Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:249](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L249)

### Missed Tick Behavior
To ensure stability during high-load scenarios or write backpressure, the collector is configured to skip missed ticks. This prevents the application from attempting to "burst-catch" multiple 5ms samples if the loop is delayed by system latency or I/O operations.

```rust
// src/main.rs:253-255
let mut interval = interval(Duration::from_millis(poll_interval_ms));
// After write backpressure, do not burst-catch every missed 5ms tick.
interval.set_missed_tick_behavior(MissedTickBehavior::Skip);
```
Sources: [src/main.rs:249-251](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L249-L251)

## Telemetry Collection Flow

Every tick of the polling interval triggers a comprehensive hardware scan across GPU and CPU interfaces.

```mermaid
sequenceDiagram
    participant PollLoop as Collection Loop
    participant NVML as NVIDIA NVML
    participant CPU as CpuMonitor (hwmon/RAPL)
    participant Buf as Data Buffer

    PollLoop->>PollLoop: Wait for Interval Tick
    PollLoop->>NVML: Request GPU Power, Clocks, Temps
    NVML-->>PollLoop: GPU Data
    PollLoop->>CPU: poll() for Tctl & Power
    CPU-->>PollLoop: CPU Data
    PollLoop->>Buf: Push GpuSample
    Note over Buf: If samples == 2000, trigger Write
```
This sequence illustrates the interactions between the main collection loop and the hardware monitoring modules at every interval tick.
Sources: [src/main.rs:307-342](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L307-L342), [src/cpu.rs:35-40](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L35-L40)

### Captured Metrics per Interval
Each sample recorded at the specified interval includes:
- **NVIDIA Data**: Power (mW), Temperature (C), Clocks (MHz), PCIe throughput, VRAM usage, and utilization percentages.
- **CPU Data**: Tctl temperature, CCD1/CCD2 temperatures, and Package Power (calculated via energy delta).
Sources: [src/main.rs:145-168](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L145-L168), [src/cpu.rs:35-40](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L35-L40)

## Summary
Customizing the polling interval in `gaming-telemetry` allows for fine-grained control over the temporal density of captured data. By setting `POLL_INTERVAL_MS`, users can tune the system for different SNN training requirements, while the internal `MissedTickBehavior::Skip` and `MAX_IN_FLIGHT_WRITES` mechanisms ensure system stability regardless of the chosen frequency.

### Adding New Games and Labels

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
