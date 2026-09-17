<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Operator Checklist & Games

The "Operator Checklist & Games" framework defines the manual procedure and labeling convention required to capture high-frequency hardware telemetry for Spiking Neural Network (SNN) training. Unlike traditional telemetry agents that hook into game processes, this system is **game-agnostic** and relies on the human operator to provide context through environment variables and specific graphics configurations.

The primary goal is to map compute load signals (Excitatory, Inhibitory, and State/Momentum) to an artificial "nervous system." Because the collector does not perform game-install verification or Steam discovery, the operator must manually ensure the workstation environment matches the expected training parameters—specifically maxing out graphics settings to saturate the GPU/CPU.

Sources: [README.md:3-17](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L17), [README.md:120-123](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L120-L123)

## Session Labeling and Resolution

Each capture session is identified by a `session_label`. This label is persisted in every row of the resulting Parquet batch to allow for multi-title training mixes or grouping during data analysis. The label resolution follows a specific precedence order and undergoes strict sanitization to ensure it is safe for inclusion in logs and data files.

### Resolution Logic
The system resolves the session label from multiple sources, prioritizing CLI inputs (primarily for testing) over environment variables. In standard production use, the `SESSION_LABEL` environment variable is the primary source.

```mermaid
flowchart TD
    Start([Start Label Resolution]) --> CLI{CLI Label?}
    CLI -- Yes --> FilterCLI[Trim & Check Empty]
    CLI -- No --> Env{Env Var?}
    FilterCLI --> Finalize[Sanitize Label]
    Env -- Yes --> FilterEnv[Trim & Check Empty]
    Env -- No --> Empty[Use Empty String]
    FilterEnv --> Finalize
    Empty --> Finalize
    Finalize --> Result([Return Sanitized String])
```
The diagram shows the logic within `resolve_session_label_from_sources`, where CLI input takes precedence over environment variables. 
Sources: [src/main.rs:107-112](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L107-L112), [src/main.rs:118-121](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L121)

### Sanitization Constraints
Labels are limited to short ASCII identifiers to prevent security risks and maintain clean data schemas.
*   **Characters Allowed**: Alphanumeric, underscores (`_`), hyphens (`-`), and periods (`.`).
*   **Maximum Length**: 64 characters.
*   **Filtering**: Non-ASCII alphanumeric characters are removed during processing.

Sources: [src/main.rs:99-105](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L99-L105), [src/main.rs:260-277](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L277)

## Operator Checklist

The operator must perform a series of manual steps to ensure data quality. The system assumes a high-performance workstation environment, specifically optimized for **RTX 5080** class hardware.

| Title | Suggested `SESSION_LABEL` | Requirement |
| :--- | :--- | :--- |
| Kingdom Come Deliverance 2 | `kcd2` | Max Settings Only |
| Resident Evil 2 Remake | `re2r` | Max Settings Only |
| Resident Evil 3 Remake | `re3r` | Max Settings Only |
| Resident Evil Requiem | `re_requiem` | Max Settings Only |
| Cyberpunk 2077 | `cp2077` | Max Settings Only |

Sources: [README.md:104-113](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L104-L113), [README.md:3-6](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L6)

### Manual Execution Workflow
Operators are instructed to use dedicated per-session directories to prevent data overwrites. The workflow follows a capture-flush-export pattern.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant OS as Shell
    participant App as gaming-telemetry
    participant Parquet as Parquet Batch

    Op->>OS: Create SESSION_DIR
    Op->>OS: Set SESSION_LABEL & Run Cargo
    OS->>App: Start Collection
    loop Every 5ms
        App->>App: Sample GPU/CPU
        App->>Parquet: Write Batch (Buffer Size 2000)
    end
    Op->>App: Ctrl+C (SIGINT)
    App->>App: Flush Final Buffer
    App-->>Op: Graceful Shutdown
```
The sequence illustrates the interaction between the operator and the telemetry collector as described in the capture examples.
Sources: [README.md:43-55](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L43-L55), [src/main.rs:133-134](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L133-L134), [src/main.rs:239-253](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L239-L253)

## Data Structure and Signals

The telemetry captured during a game session is structured to feed neuromorphic models. The `GpuSample` struct in `src/main.rs` defines the data points that the operator’s checklist aims to generate through high-load gaming.

### Telemetry Mapping
*   **Excitatory Signals**: High-frequency spikes in PCIe Rx/Tx throughput, power usage (`power_usage_mw`), and clock speeds.
*   **Inhibitory Signals**: Thermal or power throttle bitmasks (`throttle_reasons`).
*   **State Signals**: Absolute VRAM usage (`memory_used_mb`) and fan speeds.

Sources: [README.md:9-14](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L9-L14), [src/main.rs:124-131](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L124-L131)

### Field Specifications
The following fields are extracted and written to Parquet batches:

| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp_ms` | `i64` | Utc::now() converted to milliseconds |
| `session_label` | `String` | Sanitized game identifier |
| `power_usage_mw` | `u32` | Instantaneous GPU power in milliwatts |
| `cpu_tctl_c` | `f32` | CPU package temperature via k10temp |
| `cpu_package_power_w` | `f32` | Calculated delta from RAPL energy counters |

Sources: [src/main.rs:141-160](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L141-L160), [src/cpu.rs:36-40](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L36-L40)

## Privacy and Path Redaction

A critical component of the operator workflow is ensuring that personal information (such as system paths) is not leaked into logs or query outputs. The `privacy.rs` module provides helpers to redact the user's home directory.

```rust
pub fn redact_home(text: &str) -> String {
    if let Some(home) = env::var_os("HOME") {
        return redact_with_home(text, home.to_string_lossy().as_ref());
    }
    text.to_string()
}
```
Sources: [src/privacy.rs:20-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L20-L25)

This redaction is applied to all I/O error messages before they are written to stderr (Sentry was removed; there is no external error-reporting service).
Sources: [src/main.rs:199-201](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L199-L201)

## Conclusion
The "Operator Checklist & Games" system relies on manual title labeling and environment setup to generate high-quality neuromorphic training data. By enforcing strict sanitization on session labels and providing a clear execution workflow, the project ensures that hardware telemetry is consistently captured across different game titles without the need for intrusive game-specific integration code.


## System Architecture

### High-Level Architecture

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
