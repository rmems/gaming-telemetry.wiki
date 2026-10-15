<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Execution Context & Permissions

The Execution Context & Permissions within the Gaming Telemetry project define how the application interacts with the host Linux environment to collect high-frequency hardware signals. The system is designed to be game-agnostic and operates by reading from specific hardware interfaces (NVML for NVIDIA GPUs and `sysfs` for CPUs) while maintaining a strict boundary that prevents unnecessary access to user data or game files.

The execution environment relies on environment variables for configuration (such as `SESSION_LABEL` and `POLL_INTERVAL_MS`) and utilizes specific file system paths for hardware telemetry. Privacy is maintained through path redaction utilities that ensure sensitive information, like home directory paths, is not leaked in error logs or telemetry metadata.

Sources: [README.md:3-16](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L3-L16), [src/privacy.rs:1-6](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L1-L6), [src/main.rs:237-251](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L251)

## Hardware Interface Access

The application requires permissions to access specific hardware monitoring interfaces provided by the Linux kernel and NVIDIA drivers.

### NVIDIA NVML Context
The collector initializes an NVML (NVIDIA Management Library) context to interface with the GPU. It specifically targets the first available GPU (index 0) to retrieve power usage, temperatures, clock speeds, and memory utilization.

Sources: [src/main.rs:149-150](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L149-L150), [src/main.rs:310-325](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L310-L325), [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)

### CPU Monitoring Context
CPU telemetry is gathered via the `k10temp` (hwmon) driver and RAPL energy counters located in the `/sys` filesystem. The application performs path discovery within `/sys/class/hwmon` to find relevant sensor nodes.

```mermaid
flowchart TD
    Start[Init CpuMonitor] --> Discovery[Scan /sys/class/hwmon]
    Discovery --> CheckName{Name == 'k10temp'?}
    CheckName -- Yes --> StorePath[Set k10temp_base_path]
    CheckName -- No --> Discovery
    StorePath --> RAPL[Discover RAPL Path]
    RAPL --> Path1["/sys/class/powercap/amd-energy:0/energy_uj"]
    RAPL --> Path2["/sys/class/powercap/intel-rapl:0/energy_uj"]
    StorePath --> InitEnergy[Read Initial Energy]
```
The diagram shows the sequence of filesystem discovery required for CPU telemetry.
Sources: [src/cpu.rs:65-98](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L65-L98), [src/cpu.rs:14-30](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs#L14-L30)

## Environmental Configuration & Session Identification

The execution context is heavily influenced by environment variables, which determine the metadata attached to every telemetry row and the behavior of the collection loop.

| Variable | Purpose | Description |
| :--- | :--- | :--- |
| `SESSION_LABEL` | Session Tracking | A string label (e.g., `kcd2`, `cp2077`) applied to every row in a run. |
| `POLL_INTERVAL_MS` | Loop Timing | Determines the frequency of hardware polling (Default: 5ms). |
| `AGENTOS_GIT_SHA` | Versioning | Manual override for identifying the build version. |
| `AGENTOS_GIT_SHA` | Build identity | Git SHA recorded in the session manifest; falls back to the build.rs-embedded SHA, then `unknown`. |


Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:237-246](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L246), [src/main.rs:12-25](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L12-L25), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

### Session Label Sanitization
To prevent injection attacks or invalid filenames, labels are filtered to include only alphanumeric characters, underscores, dashes, and dots, with a maximum length of 64 characters.

Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)

## Data Persistence Context

Telemetry data is buffered in memory (2,000 samples per batch) before being written to the filesystem as Parquet files.

### Write Backpressure & Concurrency
The system manages concurrent writes to prevent slow I/O from causing memory exhaustion. It enforces a maximum of 2 in-flight async Parquet writes. If this limit is reached, the main loop waits for a write to complete before continuing.

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant Buf as Memory Buffer
    participant JS as JoinSet (In-Flight)
    participant Disk as Filesystem
    
    Main->>Buf: Push Sample
    Note over Buf: Capacity 2000 reached
    Main->>JS: Check length
    alt length >= 2
        Main->>JS: reclaim_in_flight (await)
        JS-->>Main: Write finished
    end
    Main->>Buf: Take Buffer
    Main->>JS: spawn_parquet_write
    JS->>Disk: Write .parquet file
```
The diagram illustrates the backpressure mechanism used during data persistence.
Sources: [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs), [src/main.rs:258-272](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L258-L272), [src/main.rs:364-379](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L364-L379)

## Privacy & Redaction Boundaries

A critical component of the execution context is the avoidance of user-identifiable information. The project explicitly states that the collector does not walk `$HOME`, Steam libraries, or Proton prefixes.

### Path Redaction
The `privacy` module provides utilities to replace absolute home directory paths with the `$HOME` literal string. This is used when reporting errors or logging paths that might contain the user's username.

```rust
pub fn redact_home(text: &str) -> String {
    if let Some(home) = env::var_os("HOME") {
        return redact_with_home(text, home.to_string_lossy().as_ref());
    }
    text.to_string()
}
```
Sources: [src/privacy.rs:13-20](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs#L13-L20), [README.md:124-129](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md#L124-L129)

## Shutdown & Signal Handling

The application context includes a graceful shutdown procedure triggered by `SIGINT` (Ctrl+C).

1.  **Stop Polling:** The main `tokio::select!` loop terminates upon receiving the signal.
2.  **Flush Buffer:** Any remaining samples in the memory buffer are written to a final Parquet batch.
3.  **Drain In-Flight:** The system waits for all pending async disk writes to complete.
4.  **Error Check:** If any Parquet writes failed during the session, the process exits with an error status.

The collector registers **one** shutdown receiver (`ShutdownSignal`) before it publishes the session manifest and keeps it alive for the whole run. On Unix it listens for `SIGINT`; on Windows it uses Tokio's Ctrl+C stream. The same receiver is passed into the write-backpressure wait (`reclaim_in_flight`), so a Ctrl+C that lands between two backpressure waits is still seen on the next wait instead of being lost. If the signal stream itself closes, the collector treats that as an error rather than a shutdown. A child-process test (`sigint_between_backpressure_waits_is_not_lost`) covers this.

Sources: [src/main.rs:46-82](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L46-L82), [src/main.rs:237-259](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L237-L259), [src/main.rs:398-404](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L398-L404)

Sources: [src/main.rs:274-282](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L274-L282), [src/main.rs:381-390](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L381-L390), [src/main.rs:247-254](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs#L247-L254)

The Gaming Telemetry system operates as a low-level hardware observer. Its execution context is defined by direct access to `/sys` and NVML, constrained by environment-based configuration, and protected by privacy-focused path redaction logic. The architecture ensures high-frequency data collection remains stable through asynchronous write management and explicit backpressure.

### Workstation Setup RTX 5080

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/README.md)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/src/privacy.rs)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/Cargo.toml)

</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*
