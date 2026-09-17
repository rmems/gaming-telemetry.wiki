<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Session Labeling System

The Session Labeling System in the `gaming-telemetry` project is a mechanism designed to categorize and tag high-frequency hardware telemetry data captured during gaming sessions. Its primary purpose is to provide a consistent identifier, the `session_label`, which is embedded into every row of the generated Parquet batches. This allows downstream neuromorphic or Spiking Neural Network (SNN) training pipelines to group, filter, and analyze data from specific titles or workloads without relying on external game-discovery tools or directory structures.

Sources: [README.md:3-9](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L9), [src/main.rs:113-115](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L113-L115)

The system is designed to be "game-agnostic," meaning it does not verify game installations or scan for active processes. Instead, it relies on operator-provided labels to distinguish between different gaming environments, such as "Cyberpunk 2077" or "Resident Evil 2 Remake." These labels serve as a key component of the [Replay Contract](#replay-contract) used for multi-title training mixes.

Sources: [README.md:12-14](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L12-L14), [README.md:73-75](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L73-L75)

## Label Resolution and Sanitization

The system resolves the session identity at runtime, primarily through environment variables. The resolution logic follows a strict hierarchy and applies sanitization to ensure data integrity and security.

### Resolution Logic
The system attempts to resolve the label through a helper function `resolve_session_label_from_sources`. In production, the primary source is the `SESSION_LABEL` environment variable. While the code supports a CLI-based label as the highest priority, the main application entry point intentionally bypasses CLI arguments to reduce the security surface area.

Sources: [src/main.rs:125-132](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L125-L132), [src/main.rs:139-141](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L139-L141)

### Sanitization Constraints
To prevent command injection or file system issues, labels are passed through a sanitization filter. This filter restricts labels to short ASCII identifiers and enforces length limits.

| Constraint | Requirement |
| :--- | :--- |
| **Allowed Characters** | Alphanumeric (A-Z, 0-9), Underscores (`_`), Hyphens (`-`), Periods (`.`) |
| **Maximum Length** | 64 characters |
| **Default Value** | Empty string if no label is provided |

Sources: [src/main.rs:118-123](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L123), [src/main.rs:322-323](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L322-L323)

```mermaid
flowchart TD
    EnvVar[Environment Variable: SESSION_LABEL] --> Resolve[resolve_session_label_from_sources]
    Resolve --> Filter[Remove non-ASCII Alphanumeric/Symbols]
    Filter --> Truncate[Truncate to 64 chars]
    Truncate --> FinalLabel[Sanitized Session Label]
    FinalLabel --> DataRecord[GpuSample Struct]
```
The diagram above illustrates the transformation of a raw user input into a sanitized label suitable for data storage.
Sources: [src/main.rs:118-132](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L132)

## Data Integration

The `session_label` is a first-class citizen in the telemetry data model. It is included in the `GpuSample` struct and subsequently written to the Parquet output files.

### Implementation in Telemetry Loop
During the main polling loop, the resolved label is cloned and attached to every hardware sample collected from the GPU (via NVML) and CPU (via `CpuMonitor`).

```rust
// src/main.rs:248-268
let sample = GpuSample {
    timestamp: Utc::now(),
    session_label: session_label.clone(),
    power_usage_mw: power_usage,
    // ... other metrics ...
    cpu_package_power_w,
};
```
Sources: [src/main.rs:146-147](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L146-L147), [src/main.rs:248-268](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L248-L268)

### Storage Schema
When data is flushed to disk via the `polars` library, the `session_label` is included as a specific column in the Parquet batch. This ensures that even if files from different sessions are moved or merged, the source game remains identifiable within the dataset.

| Parquet Column | Type | Description |
| :--- | :--- | :--- |
| `session_label` | String | The sanitized identifier for the game/session |
| `timestamp_ms` | i64 | Epoch time in milliseconds |
| `power_usage_mw` | u32 | GPU power consumption |

Sources: [src/main.rs:172-192](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L192), [README.md:27-27](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L27)

## Operator Workflow

The labeling system relies on an "Operator Checklist" rather than automated code-based discovery. Users are expected to manually set the label during the capture process to ensure the resulting data is correctly categorized for training.

```mermaid
sequenceDiagram
    participant User as Operator
    participant Shell as CLI Environment
    participant GT as gaming-telemetry
    participant Parquet as Parquet Storage

    User->>Shell: export SESSION_LABEL=kcd2
    User->>Shell: cargo run --release
    Shell->>GT: Start capture loop
    Note over GT: Resolves 'kcd2' via env
    GT->>GT: Collect GPU/CPU metrics
    GT->>Parquet: Write batch with session_label="kcd2"
    User->>GT: Ctrl+C (Flush)
```
The sequence diagram shows how an operator provides the session context before starting the telemetry collector.
Sources: [README.md:43-50](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L43-L50), [src/main.rs:293-300](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L293-L300)

### Recommended Labels
The project provides a set of standard labels for consistency across different operators:
*   `kcd2`: Kingdom Come Deliverance 2
*   `re2r`: Resident Evil 2 Remake
*   `re3r`: Resident Evil 3 Remake
*   `cp2077`: Cyberpunk 2077

Sources: [README.md:85-92](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L85-L92)

## Security and Privacy Context

While the Session Labeling System facilitates data organization, it is distinct from the project's privacy systems. The labeling system uses simple string sanitization, whereas the `privacy` module handles the redaction of absolute home paths in error logs and query displays to prevent the leakage of personal information (e.g., $HOME directory paths).

Sources: [src/privacy.rs:1-8](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L8), [src/main.rs:205-212](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L205-L212)

## Summary

The Session Labeling System provides a lightweight, manual tagging mechanism that avoids the complexity and privacy risks of scanning user filesystems. By enforcing sanitization and embedding the `session_label` directly into the Parquet data stream, it creates a robust foundation for multi-game telemetry analysis and neuromorphic model training.

Sources: [README.md:73-83](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L73-L83), [src/main.rs:118-123](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L118-L123)

### Signal Replay Pipeline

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

### Session Label in the Canonical CSV

The `session_label` is also carried into the canonical CSV export: `CANONICAL_COLUMNS` in `gaming_telemetry::export` appends `session_label` **last** (after the five measurement columns), so a consumer reading the original five columns positionally keeps working while multi-title captures become separable in the CSV replay contract.
