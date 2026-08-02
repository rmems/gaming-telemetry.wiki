<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Parquet Batch Writer

The **Parquet Batch Writer** is a core component of the `gaming-telemetry` project, responsible for the high-frequency collection and persistence of hardware performance metrics. It aggregates telemetry data from NVIDIA GPUs (via NVML) and Linux CPUs into structured batches, which are then asynchronously written to the filesystem in Apache Parquet format. This system is optimized for workstation telemetry capture, specifically intended for neuromorphic and Spiking Neural Network (SNN) training workloads.

The module operates by buffering `GpuSample` structures in memory until a defined threshold is reached, at which point it triggers a background write task. This architecture ensures that the high-frequency polling (defaulting to 5ms intervals) is not blocked by disk I/O, utilizing backpressure mechanisms to manage outstanding write operations.

## Architecture and Data Flow

The telemetry system follows a producer-consumer pattern where the main event loop polls hardware sensors and a pool of background tasks handles the serialization and writing of data batches.

### Data Polling and Buffering
The main loop utilizes `tokio::time::interval` to trigger hardware reads. It collects data from `nvml_wrapper` for GPU metrics and a custom `CpuMonitor` for CPU metrics. These samples are pushed into a `Vec<GpuSample>` buffer with a capacity of 2000 samples.

```mermaid
flowchart TD
    Start[Main Loop Start] --> Poll[Poll GPU/CPU Sensors]
    Poll --> CreateSample[Create GpuSample]
    CreateSample --> Buffer[Add to Buffer]
    Buffer --> CheckFull{Buffer Full?}
    CheckFull -- No --> Start
    CheckFull -- Yes --> Reclaim[Reclaim Finished Writes]
    Reclaim --> Spawn[Spawn Async Parquet Write]
    Spawn --> Reset[Reset Buffer]
    Reset --> Start
```
The flow above describes the steady-state collection cycle within the `main` function.
Sources: [src/main.rs:252-321](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L252-L321), [src/main.rs:136-136](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136)

### Asynchronous Persistence
To prevent disk latency from interfering with high-frequency polling, writing is offloaded to `tokio::task::spawn_blocking`. The system enforces a limit of two concurrent "in-flight" writes to prevent unbounded memory growth if the storage medium is slow.

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant InFlight as JoinSet (In-Flight)
    participant Disk as Filesystem (Parquet)
    
    Main->>Main: Buffer reaches 2000 samples
    Main->>InFlight: spawn_parquet_write(samples, batch_id)
    activate InFlight
    InFlight->>Disk: ParquetWriter::finish(&mut df)
    Note right of Disk: Write batch to .parquet file
    Disk-->>InFlight: Success/Error
    deactivate InFlight
    Main->>InFlight: reclaim_in_flight()
    InFlight-->>Main: Results processed
```
This sequence ensures that the collection remains game-agnostic and performs at sub-10ms intervals without jitter.
Sources: [src/main.rs:175-191](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L175-L191), [src/main.rs:215-231](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L215-L231)

## Data Structures and Schema

The system relies on the `GpuSample` struct to aggregate all telemetry points before they are converted into a Polars DataFrame for Parquet serialization.

### GpuSample Field Definitions
| Field | Type | Description | Source |
| :--- | :--- | :--- | :--- |
| `timestamp` | `DateTime<Utc>` | Record time in UTC | [src/main.rs:109](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L109) |
| `session_label` | `String` | Sanitized ASCII identifier for the game session | [src/main.rs:110](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L110) |
| `power_usage_mw` | `u32` | GPU Power usage in milliwatts | [src/main.rs:111](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L111) |
| `temperature_c` | `u32` | GPU temperature in Celsius | [src/main.rs:112](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L112) |
| `throttle_reasons` | `u64` | Bitmask of GPU thermal/power throttle reasons | [src/main.rs:118](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118) |
| `cpu_tctl_c` | `f32` | CPU Tctl temperature via Linux k10temp | [src/main.rs:124](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L124) |
| `cpu_package_power_w` | `f32` | Calculated CPU package power in Watts | [src/main.rs:127](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L127) |

### Parquet Schema Mapping
When writing to Parquet, the `write_to_parquet` function maps the `GpuSample` fields to columns in a Polars DataFrame. 
Sources: [src/main.rs:141-173](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L141-L173)

## Configuration and Control

The behavior of the Batch Writer is controlled through environment variables and internal constants that manage backpressure and polling frequency.

| Configuration | Default | Description |
| :--- | :--- | :--- |
| `POLL_INTERVAL_MS` | `5` | Milliseconds between sensor polls |
| `SESSION_LABEL` | `""` | User-defined label for the current session (e.g., `kcd2`, `cp2077`) |
| `BUFFER_SIZE` | `2000` | Number of samples before flushing a batch to disk |
| `MAX_IN_FLIGHT_WRITES` | `2` | Max concurrent Parquet write tasks to prevent memory overflow |

Sources: [src/main.rs:136-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L138), [src/main.rs:248-251](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L248-L251), [README.md:47-49](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L47-L49)

## Error Handling and Privacy

The Batch Writer integrates with Sentry for error tracking and employs path redaction to ensure local system information is not leaked in logs.

### Privacy Redaction
The `privacy` module provides helpers to replace absolute home directory paths with a `$HOME` placeholder. This is applied to error messages before they are sent to Sentry.
```rust
pub fn redact_personal_path(path: &str) -> String {
    let redacted = redact_home(path);
    redacted
}
```
Sources: [src/privacy.rs:24-28](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L24-L28), [src/main.rs:197-202](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L197-L202)

### Shutdown Logic
A graceful shutdown procedure is implemented to ensure the final (potentially incomplete) batch is written to disk when a `Ctrl+C` signal is received. It awaits all in-flight writes before exiting.
Sources: [src/main.rs:233-242](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L233-L242)

## Summary
The Parquet Batch Writer provides a robust mechanism for high-frequency telemetry capture. By combining Polars for efficient data serialization, Tokio for non-blocking I/O, and specialized Linux hardware monitoring, it creates a high-fidelity dataset suitable for training neuromorphic models while maintaining system stability during intense gaming workloads.
Sources: [README.md:5-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L15), [Cargo.toml:10-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml#L10-L15)

### Parquet Output Schema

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
