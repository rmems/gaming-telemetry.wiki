<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Data Batching Mechanism

The Data Batching Mechanism in `gaming-telemetry` is designed to efficiently collect high-frequency GPU and CPU performance metrics and persist them to disk for later use in Spiking Neural Network (SNN) training. By grouping individual telemetry samples into discrete batches, the system minimizes I/O overhead and ensures that data is structured in a format (Apache Parquet) optimized for large-scale analytical queries and machine learning workloads.

The mechanism operates by polling hardware sensors at a high frequency (defaulting to 5ms), buffering these samples in memory until a predefined threshold is reached, and then asynchronously flushing that buffer to a Parquet file. This design incorporates backpressure management to prevent memory exhaustion during slow disk I/O operations and ensures a graceful shutdown to prevent data loss.
Sources: [README.md:1-15](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L15), [src/main.rs:135-136](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L135-L136)

## Architecture and Data Flow

The batching process follows a cyclical pipeline: Hardware Polling → In-Memory Buffering → Asynchronous Serialization.

```mermaid
flowchart TD
    subgraph Collection_Loop[Collection Loop]
        A[Poll NVML & CPU] --> B[Create GpuSample]
        B --> C[Push to Vec Buffer]
    end
    C --> D{Buffer Full?}
    D -- Yes --> E[Reclaim In-Flight Writes]
    E --> F[Spawn Async Parquet Write]
    F --> G[Clear Buffer]
    D -- No --> A
    
    subgraph Storage[Disk Storage]
        F --> H[(Parquet Files)]
    end
```
*The diagram above illustrates the telemetry lifecycle from sensor acquisition to batch persistence.*
Sources: [src/main.rs:253-333](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L253-L333)

### Telemetry Sampling
The system captures a comprehensive `GpuSample` struct that aggregates data from both NVIDIA's NVML and Linux-specific CPU monitors (via `k10temp` and `RAPL`).

| Field Category | Key Metrics | Source Component |
| :--- | :--- | :--- |
| **GPU Core** | Power (mW), Temp (C), Graphics Clock (MHz) | `nvml_wrapper` |
| **GPU Memory** | Memory Clock, VRAM Used/Total (MB) | `nvml_wrapper` |
| **Throughput** | PCIe Rx/Tx (kbps), Enc/Dec Util (%) | `nvml_wrapper` |
| **CPU State** | Tctl Temp, CCD Temps, Package Power (W) | `CpuMonitor` |
| **Metadata** | Timestamp (UTC), Session Label | System/Env |

Sources: [src/main.rs:114-133](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L114-L133), [src/cpu.rs:36-70](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L70)

### Batch Buffering and Thresholds
Samples are collected into a `Vec<GpuSample>` buffer. The batching behavior is governed by two primary constants:
- `BUFFER_SIZE`: Set to **2000** samples. At the default 5ms poll interval, this represents approximately 10 seconds of telemetry data per batch.
- `MAX_IN_FLIGHT_WRITES`: Set to **2**, limiting the number of concurrent asynchronous disk writes to prevent memory spikes if the storage medium is slow.

Sources: [src/main.rs:135-137](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L135-L137), [src/main.rs:309-322](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L309-L322)

## Batch Persistence (Parquet Serialization)

When a buffer reaches its capacity, the system initiates an asynchronous write operation.

### Data Transformation
Before writing, the `Vec<GpuSample>` is converted into a columnar format using the `polars` library. This involves mapping struct fields into individual vectors for each metric to construct a `DataFrame`.
Sources: [src/main.rs:139-178](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L139-L178)

### Asynchronous I/O and Backpressure
The application utilizes `tokio::task::spawn_blocking` to perform the Parquet serialization on a thread pool, ensuring that high-frequency polling is not interrupted by blocking I/O. 

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant Reclaimer as Reclaim Manager
    participant Disk as Async Writer
    
    Main->>Main: Buffer reaches 2000 samples
    Main->>Reclaimer: Check in-flight count
    alt Count >= 2
        Reclaimer->>Main: Wait for existing write to finish
    end
    Main->>Disk: spawn_parquet_write(samples, batch_id)
    Disk->>Disk: ParquetWriter::finish()
    Disk-->>Main: Write Result
```
*Sequence of events during a buffer flush, demonstrating the backpressure mechanism.*
Sources: [src/main.rs:197-208](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L197-L208), [src/main.rs:223-238](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L223-L238)

## Configuration and Environment

The batching mechanism's behavior is influenced by several runtime environment variables:

- `POLL_INTERVAL_MS`: Controls the granularity of the data. Defaults to 5ms.
- `SESSION_LABEL`: A string tag applied to every row in the batch, used for categorizing data by game title (e.g., `kcd2`, `cp2077`).
- `AGENTOS_GIT_SHA`: Preferred source of the build git SHA recorded in the session manifest (falls back to the build.rs-embedded SHA, then `unknown`).

Sources: [src/main.rs:98-110](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L98-L110), [src/main.rs:265-271](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L265-L271), [README.md:46-51](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L46-L51)

## Error Handling and Privacy

During the batching process, errors (such as disk full or permission issues) are handled by:
1.  **Redaction**: Any paths in error messages are passed through `privacy::redact_personal_path` to replace local user directories with `$HOME`.
2.  **Reporting**: Failures are written to stderr with path redaction; Sentry was removed from the project.
3.  **Graceful Shutdown**: Upon receiving `Ctrl+C`, the system executes `perform_shutdown`, which flushes the current remaining buffer and waits for all in-flight writes to complete before exiting.

Sources: [src/privacy.rs:1-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L25), [src/main.rs:210-221](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L210-L221), [src/main.rs:245-261](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L245-L261)

## Conclusion

The Data Batching Mechanism provides a robust framework for high-fidelity hardware monitoring. By utilizing in-memory buffering and the Parquet format, it ensures that the high-frequency telemetry required for SNN training is captured with minimal impact on system performance while maintaining strict data integrity and privacy.
Sources: [README.md:1-10](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L1-L10), [src/main.rs:336-340](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L336-L340)

### DuckDB Query Integration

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
