<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Adding New Games and Labels

## Introduction

The gaming-telemetry collector is designed to be **game-agnostic**, meaning it does not require deep integration with game files, Steam discovery, or mod scanners to function. Instead, it relies on hardware-level metrics captured via NVIDIA NVML and Linux CPU sensors. To differentiate between various workloads (such as different games or graphics settings), the system utilizes a `SESSION_LABEL` mechanism.

When adding a "new game" to the dataset, the process is primarily an operational task. The operator selects a unique label, ensures the game is running at the desired fidelity (typically "Max Settings"), and executes the collector. This approach ensures that the telemetry remains focused on the hardware's "nervous system"—capturing excitatory and inhibitory signals like power spikes and thermal throttling—without needing to track the game's internal state.

Sources: [README.md:5-20](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L5-L20), [README.md:100-105](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L100-L105)

## Label Management and Resolution

Labels serve as the primary identifier for training data, appearing in every row of the exported Parquet files. The resolution of these labels follows a specific priority and sanitization logic to ensure data integrity and prevent security issues like path injection.

### Label Resolution Logic

The system resolves the session label at runtime, prioritizing environment variables. While the codebase contains structures to support CLI-based labels for testing, the production collector primarily reads from the `SESSION_LABEL` environment variable.

```mermaid
flowchart TD
    Start[Start Collector] --> CheckEnv{SESSION_LABEL set?}
    CheckEnv -- Yes --> Sanitize[Apply Sanitization]
    CheckEnv -- No --> Empty[Use Empty String]
    Sanitize --> Filter[Keep Alphanumeric/._-]
    Filter --> Truncate[Truncate to 64 chars]
    Truncate --> Final[Assign to session_label column]
```
The flow above illustrates how the `SESSION_LABEL` is processed before being embedded into the telemetry stream.
Sources: [src/main.rs:113-140](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L113-L140), [src/main.rs:374-400](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L374-L400)

### Sanitization Rules

To maintain clean data and avoid issues during file export or database queries, the `sanitize_session_label` function enforces the following constraints:
*   **Characters**: Only ASCII alphanumeric characters, underscores (`_`), hyphens (`-`), and periods (`.`) are permitted.
*   **Length**: Labels are truncated to a maximum of 64 characters.
*   **Security**: The system intentionally avoids reading CLI arguments for labels in production to reduce the attack surface.

Sources: [src/main.rs:113-118](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L113-L118), [src/main.rs:136-138](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L136-L138)

## Operational Workflow for New Titles

Since the collector does not verify game installs, the operator must follow a manual checklist to ensure high-quality data collection.

### Capture Procedure

1.  **Environment Setup**: Create a unique directory for the session to prevent batch overwrites.
2.  **Configuration**: Set the `SESSION_LABEL` to the desired game identifier.
3.  **Execution**: Run the collector while playing the game at maximum settings.
4.  **Finalization**: Use `Ctrl+C` to trigger a graceful shutdown, which flushes the remaining telemetry buffer to a Parquet file.

| Title Example | Suggested `SESSION_LABEL` | Requirement |
| :--- | :--- | :--- |
| Kingdom Come Deliverance 2 | `kcd2` | Max settings |
| Resident Evil 2 Remake | `re2r` | Max settings |
| Cyberpunk 2077 | `cp2077` | Max settings |

Sources: [README.md:42-65](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L42-L65), [README.md:110-118](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L110-L118)

### Data Flow for New Labels

When a new session starts with a label, the data flows through several stages before becoming a canonical dataset for training.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Coll as Telemetry Collector
    participant PQ as Parquet Batch
    participant CSV as Canonical CSV
    Op->>Coll: Set SESSION_LABEL=new_game
    Coll->>Coll: Poll NVML & CPU sensors (5ms)
    Coll->>PQ: Write batch with session_label
    Op->>Coll: SIGINT (Ctrl+C)
    Coll->>PQ: Flush final buffer
    Op->>CSV: Run export_csv tool
    Note right of CSV: 6-column canonical schema (session_label last)
```
This diagram depicts the lifecycle of telemetry data from the initial labeling by an operator to the final CSV export used for SNN training.
Sources: [README.md:85-98](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L85-L98), [src/main.rs:275-350](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L275-L350)

## Telemetry Schema with Labels

The `session_label` is a first-class citizen in the data model. It is included in the `GpuSample` struct and subsequently written into the Parquet files alongside hardware metrics.

### Key Data Structures

The `GpuSample` struct captures the following fields for every poll interval:
*   **`timestamp`**: Time of capture (UTC).
*   **`session_label`**: The sanitized string identifying the game/session.
*   **Hardware Metrics**: Power (mW), Temperature (C), Clocks (MHz), PCIe throughput, and CPU metrics (Tctl, CCD temps, Package Power).

Sources: [src/main.rs:142-166](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L142-L166), [src/main.rs:188-210](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L188-L210)

### Parquet Column Mapping

| Parquet Column | Source Field | Description |
| :--- | :--- | :--- |
| `session_label` | `sample.session_label` | The identifier for the game/workload |
| `power_usage_mw` | `sample.power_usage_mw` | GPU power draw in milliwatts |
| `cpu_tctl_c` | `sample.cpu_tctl_c` | CPU Tctl temperature from k10temp |
| `throttle_reasons_bitmask`| `sample.throttle_reasons` | Bitmask of GPU performance limiters |

Sources: [src/main.rs:188-215](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L188-L215), [src/cpu.rs:50-65](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L50-L65)

## Conclusion

Adding new games to the `gaming-telemetry` project is a straightforward process centered on the `SESSION_LABEL` environment variable. By leveraging a game-agnostic hardware polling approach and a strict sanitization pipeline, the system allows researchers to quickly expand their datasets for neuromorphic training by simply tagging new play sessions with descriptive, safe identifiers.

### Extending Telemetry Metrics

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs)
- [src/cpu.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs)
- [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs)
- [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)
- [Cargo.toml](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/Cargo.toml)
</details>

---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `7dcb24a` (main @ 0.1.0)*
