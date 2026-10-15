<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Troubleshooting Collection Issues

## Introduction

Troubleshooting collection issues in the gaming-telemetry project involves diagnosing failures in high-frequency GPU and CPU data acquisition, Parquet file serialization, and environment configuration. The system is designed as a neuromorphic data collector that interfaces with NVIDIA NVML and Linux-specific CPU sensors to generate training data for Spiking Neural Networks (SNNs).

The collector operates by polling hardware at a default interval of 5ms, buffering samples, and asynchronously writing batches to disk. Understanding this pipeline is critical for resolving issues such as missed samples, disk write failures, or incorrect sensor discovery on Linux systems.

Sources: [README.md:3-14](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L3-L14), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Hardware Discovery and Sensor Failures

The collector relies on specific Linux kernel interfaces and NVIDIA drivers to function. Issues often arise when the expected `/sys` paths or NVML libraries are missing or inaccessible.

### GPU Interface (NVML)
The application initializes the NVIDIA Management Library (NVML) and targets the first available GPU (index 0). Failure to initialize typically indicates missing NVIDIA drivers or insufficient permissions.

```mermaid
flowchart TD
    Start[Main Initialization] --> NVML_Init{NVML Init}
    NVML_Init -- Success --> Device_Select[Select Device Index 0]
    NVML_Init -- Failure --> Exit[Panic/Return Error]
    Device_Select -- Found --> Loop[Start Collection Loop]
    Device_Select -- Not Found --> Exit
```
The diagram shows the initial hardware discovery flow for GPU telemetry.
Sources: [src/main.rs:249-252](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L249-L252)

### CPU Interface (hwmon & RAPL)
CPU telemetry uses the `k10temp` driver for AMD temperatures and RAPL (Running Average Power Limit) for power consumption. If these paths are not discovered, the collector returns `0.0` for CPU metrics.

| Metric | Source Path / Method | Error Behavior |
| :--- | :--- | :--- |
| **Tctl Temp** | `/sys/class/hwmon/hwmon*/temp1_input` | Returns `0.0` if path missing |
| **CCD Temps** | `temp3_input` / `temp4_input` | Returns `0.0` if unavailable |
| **Package Power** | `/sys/class/powercap/*/energy_uj` | Uses time-delta; returns `0.0` if energy counter resets or is missing |

Sources: [src/cpu.rs:37-70](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L37-L70), [src/cpu.rs:96-126](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L96-L126)

## Environment and Configuration Issues

The collector's behavior is heavily influenced by environment variables. Incorrect settings can lead to performance degradation or metadata loss.

### Session Labeling
A `SESSION_LABEL` is required for every run. If not provided, it defaults to an empty string after sanitization. Sanitization limits labels to 64 ASCII alphanumeric characters, underscores, dashes, or dots.

```mermaid
flowchart TD
    Env[Read SESSION_LABEL] --> Filter[Trim & Filter Empty]
    Filter --> Sanitize[Sanitize: Alphanumeric only]
    Sanitize --> Truncate[Limit to 64 chars]
    Truncate --> Result[Final Session Label]
```
The flow of session label resolution and sanitization.
Sources: [src/main.rs:138-155](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L138-L155)

### Poll Interval and Backpressure
The `POLL_INTERVAL_MS` (default: 5ms) determines the frequency. If disk I/O is slower than the collection rate, the system implements backpressure by skipping missed ticks and capping in-flight Parquet writes to 2 batches.

Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:302-307](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L302-L307), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Logging and Data Integrity

The system uses a privacy-aware redaction layer for logs; errors are written to stderr (Sentry was removed).

### Path Redaction in Logs
When reporting errors (e.g., Parquet write failures), the system redacts the user's `$HOME` path to prevent leaking personal information in logs.

```rust
pub fn redact_home(text: &str) -> String {
    if let Some(home) = env::var_os("HOME") {
        return redact_with_home(text, home.to_string_lossy().as_ref());
    }
    text.to_string()
}
```
Sources: [src/privacy.rs:15-21](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L15-L21), [src/main.rs:247-253](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L247-L253)

### Parquet Write Failures
The collector tracks `write_failures`. If a shutdown is triggered (Ctrl+C) and any in-flight writes failed, the process exits with an error status.

```mermaid
sequenceDiagram
    participant C as Collection Loop
    participant B as Buffer
    participant W as Async Writer
    participant D as Disk
    
    C->>B: Push GpuSample
    Note over B: Buffer reaches 2000 items
    B->>W: Spawn Parquet Task
    W->>D: Write .parquet file
    alt Write Success
        D-->>W: OK
    else Write Failure
        D-->>W: IO Error
        W->>C: Record write_failure++
        Note right of C: Error written to stderr with paths redacted
    end
```
The sequence of data flow from collection to disk, including error handling.
Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:274-291](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L274-L291)

## Troubleshooting Summary

To resolve collection issues, verify that:
1. NVIDIA drivers are active and `nvidia-smi` works.
2. The user has read access to `/sys/class/hwmon` and `/sys/class/powercap`.
3. `SESSION_LABEL` is set to distinguish training runs.
4. Disk space is sufficient for Parquet batches (2000 samples per batch).


Sources: [README.md:40-50](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L40-L50), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)


## Extensibility & Customization

### Customizing Polling Intervals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
