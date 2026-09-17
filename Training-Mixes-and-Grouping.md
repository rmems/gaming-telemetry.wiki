<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Training Mixes & Grouping

Training Mixes and Grouping in the `gaming-telemetry` project refers to the systematic categorization and organization of high-frequency hardware telemetry data for Spiking Neural Network (SNN) training. By utilizing session labels and dedicated directory structures, the system enables the creation of multi-title datasets where compute loads from different games are captured as distinct, labeled sequences.

The collector is game-agnostic and relies on an operator-driven checklist to define labels for various gaming titles. These labels are embedded into every row of the Parquet batches, allowing downstream training pipelines to group data by title or specific play sessions for multi-title training mixes.
Sources: [README.md:3-13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L3-L13), [README.md:92-94](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L92-L94)

## Session Labeling Logic

The primary mechanism for grouping telemetry data is the `session_label`. This label is a string identifier that remains constant for every row within a specific execution run of the collector. The resolution of this label follows a specific precedence and sanitization process to ensure data integrity and security.

### Resolution Precedence
The system resolves the session label from multiple sources, prioritizing explicit configuration over defaults:
1.  **Environment Variable**: The `SESSION_LABEL` environment variable is the primary source for production runs.
2.  **Unit Test Parameter**: A CLI-style parameter used exclusively for testing sanitization logic.
3.  **Fallback**: If no label is provided, it defaults to an empty string.

Sources: [src/main.rs:113-134](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L113-L134)

### Sanitization Constraints
To prevent security issues such as path injection or shell exploits, the label is strictly sanitized. The logic filters the input to allow only ASCII alphanumeric characters and a specific set of symbols (`_`, `-`, `.`). Labels are also truncated to a maximum length of 64 characters.
Sources: [src/main.rs:105-111](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L105-L111), [src/main.rs:260-285](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L260-L285)

```mermaid
flowchart TD
    Env[ENV: SESSION_LABEL] --> Resolve[resolve_session_label]
    Resolve --> Filter[Filter: ASCII Alphanumeric / _ - .]
    Filter --> Truncate[Truncate to 64 chars]
    Truncate --> FinalLabel[Final session_label]
    FinalLabel --> GpuSample[GpuSample Struct]
```
The diagram shows the flow of a raw label string from the environment through sanitization filters before being assigned to the telemetry sample structure.
Sources: [src/main.rs:105-134](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L105-L134)

## Data Structure and Grouping

Telemetry is captured into a `GpuSample` struct, which includes both the `session_label` and a high-resolution timestamp. When written to Parquet files, these labels serve as the primary key for grouping different training "mixes."

### Telemetry Data Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp_ms` | `Int64` | Millisecond-precision Unix timestamp. |
| `session_label` | `String` | Labeled identifier for the gaming title/session. |
| `power_usage_mw` | `UInt32` | GPU power consumption in milliwatts. |
| `cpu_package_power_w` | `Float32` | CPU package power derived from RAPL energy deltas. |
| `pstate` | `UInt32` | GPU Performance state. |
| `throttle_reasons_bitmask` | `UInt64` | GPU performance limiters (thermal/power). |

Sources: [src/main.rs:136-159](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L159), [src/main.rs:175-200](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L175-L200), [src/cpu.rs:77-101](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L101)

### Directory-Based Organization
Operators are encouraged to use a per-session directory structure to prevent data overwrites and facilitate grouping by folder. A typical capture workflow involves creating a directory named after the game and a timestamp.

```bash
TS=$(date +%Y%m%d_%H%M%S)
SESSION_DIR="neuromorphic_data/kcd2_${TS}"
mkdir -p "$SESSION_DIR"
SESSION_LABEL=kcd2 cargo run --release
```
Sources: [README.md:38-55](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L38-L55)

## Multi-Title Mix Architecture

For SNN training, the collector supports "multi-title training mixes." This is achieved by aggregating Parquet files from different sessions and grouping the data points by their `session_label`.

```mermaid
graph TD
    subgraph Capture_Phase
        KCD2[Session: kcd2] --> P1[Batch 1...N]
        RE2[Session: re2r] --> P2[Batch 1...N]
        CP[Session: cp2077] --> P3[Batch 1...N]
    end

    subgraph Training_Mix
        P1 -- group by session_label --> Mix[Neuromorphic Training Dataset]
        P2 -- group by session_label --> Mix
        P3 -- group by session_label --> Mix
    end

    Mix --> SNN[SNN Training Pipeline]
```
This architecture allows the neuromorphic model to learn how different compute workloads (e.g., *Cyberpunk 2077* vs *Resident Evil 2*) affect hardware state/momentum.
Sources: [README.md:6-13](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L6-L13), [README.md:92-94](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L92-L94)

## Implementation Details

### Batching and Flushing
Telemetry is collected at a default 5ms interval (`POLL_INTERVAL_MS`). Samples are buffered (default `BUFFER_SIZE = 2000`) before being written as a batch to a Parquet file. Each batch file includes the `session_label` for every record to ensure the group identity is preserved even if files are moved.
Sources: [src/main.rs:161-163](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L161-L163), [src/main.rs:215-225](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L215-L225)

### Source Privacy in Logs
When errors occur during the writing or grouping process, file paths are redacted to protect user privacy. The `privacy::redact_home` / `redact_personal_path` functions replace absolute home directory paths with `$HOME` (and login-name components with `$USER`) in log output.
Sources: [src/privacy.rs:18-24](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L18-L24), [src/main.rs:242-246](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L242-L246)

## Summary
Training Mixes & Grouping in `gaming-telemetry` provides a structured approach to hardware signal collection. By combining environment-based `session_label` resolution with high-frequency polling and Parquet batching, the system generates organized datasets suitable for teaching neuromorphic models the relationship between game workloads and GPU/CPU telemetry.
Sources: [README.md:92-94](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L92-L94), [src/main.rs:136-159](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L159)


## Deployment & Infrastructure

### Compiling from Source

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
