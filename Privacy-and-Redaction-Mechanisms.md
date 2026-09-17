<!-- Cubic wiki source=rmems/gaming-telemetry export=rmems-gaming-telemetry-wiki-v1.md page=p-intro+siblings mirrored_by=Grok Build: Grok 4.5 (high) -->

# Privacy and Redaction Mechanisms

## Introduction

The Privacy and Redaction Mechanisms in the `gaming-telemetry` project are designed to ensure that sensitive user information, specifically absolute file system paths, is never exposed in logs, error reports, or telemetry metadata. The system operates on a principle of "safe handling," where the collector intentionally avoids scanning sensitive directories such as `$HOME`, Steam libraries, or Proton prefixes.

The primary scope of these mechanisms is to sanitize output for error logging and query display. By substituting identifiable path prefixes with generic placeholders like `$HOME`, the project maintains technical transparency for debugging without compromising the privacy of the workstation operator.

Sources: [src/privacy.rs:1-6](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L1-L6), [README.md:92-95](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L92-L95)

## Path Redaction Logic

The core privacy functionality is centered on the redaction of the user's home directory path. This prevents absolute paths that include usernames or specific directory structures from being leaked into external logs.

### Home Path Redaction

The system retrieves the `HOME` environment variable and searches for its occurrence within string data. If a match is found, the absolute path is replaced with the literal string `$HOME`. The implementation includes safety checks to avoid redacting the root directory (`/`) or empty strings, which could lead to corrupted or meaningless output.

### No More Failing Open Without HOME

`redact_personal_path` no longer returns text unchanged when `HOME` is unset — routine for a systemd unit or a container. It also replaces **whole path components equal to the login name** with the literal `$USER`. The login name is resolved from `USER`/`LOGNAME` or the last component of `$HOME` (covering external media like `/run/media/<user>/…`, where the path never passes through the home directory).

The replacement is component-wise, never substring: a word that merely contains the name (`alice` inside `/opt/alicent`) is untouched. Ambiguous names are refused — `root` (identifies nobody) and any name under three characters, plus a never-a-username list (`home`, `users`, `media`, `mnt`, `run`, `var`, `tmp`, `usr`, `proc`, `empty`, `nonexistent`). There is also a structural `/home/<name>` pass that only matches at a path root, so `/srv/home/captures/run1` does not misread `captures` as a username.

```mermaid
flowchart TD
    Start[Input Text String] --> GetHome{Get $HOME Env}
    GetHome -- Set --> Replace[Replace Home Path with '$HOME']
    GetHome -- Not Set --> UserName[Resolve login name from USER/LOGNAME/$HOME tail]
    Replace --> UserComp[Replace whole path components equal to login name with '$USER']
    UserName --> UserComp
    UserComp --> HomeRoot[Structural '/home/&lt;name&gt;' pass at path roots]
    HomeRoot --> Final[Return Redacted String]
```
Sources: [src/privacy.rs:8-25](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L8-L25)

### Personal Path Sanitization

The standard entry point is `redact_personal_path`, the top-level wrapper for all personal data redaction logic: `$HOME` prefix redaction, whole-component `$USER` redaction, and the structural `/home/<name>` pass.

Sources: [src/privacy.rs:29-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L29-L35)

## Data Collection Privacy

Privacy is also enforced by the architectural design of the telemetry collector. The system is explicitly "game-agnostic" and hardware-focused, meaning it does not interact with game files or user accounts.

### Key Privacy Design Principles
*   **No Discovery**: The collector does not perform Steam/Proton discovery or mod scanning.
*   **Hardware Only**: Data is sourced strictly from NVIDIA NVML and Linux `/sys/class/hwmon` or `/sys/class/powercap` interfaces.
*   **Explicit Labeling**: Session identification is handled via an operator-provided `SESSION_LABEL` rather than derived from game executables or paths.

Sources: [README.md:6-12](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md#L6-L12), [src/cpu.rs:77-105](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/cpu.rs#L77-L105)

## Implementation in Error Reporting

Redaction is integrated directly into the error handling and logging pipeline. When I/O errors occur during Parquet batch writes, the error message is passed through the redaction engine before being printed to stderr.

```mermaid
sequenceDiagram
    participant W as Writer
    participant P as Privacy Module
    participant S as Stderr
    W->>W: Parquet Write Fails
    W->>P: redact_personal_path(ErrorMsg)
    P-->>W: Redacted Error String
    W->>S: eprintln(Redacted)
```
This sequence illustrates how redaction acts as a filter between internal errors and external reporting.
Sources: [src/main.rs:172-178](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L178), [src/main.rs:206-211](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L206-L211)

### Summary of Redaction Components

| Function | Input | Purpose | File Path |
| :--- | :--- | :--- | :--- |
| `redact_home` | `&str` | Replaces occurrences of `$HOME` path with literal "$HOME". | `src/privacy.rs` |
| `redact_personal_path` | `&str` | Top-level wrapper for all personal data redaction logic. | `src/privacy.rs` |
| `sanitize_session_label` | `&str` | Filters session tags to short ASCII alphanumeric identifiers. | `src/main.rs` |

Sources: [src/privacy.rs:18-35](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs#L18-L35), [src/main.rs:100-106](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L100-L106)

## Integration with Error Reporting

Sentry was **removed** from the project. Error tracking is plain stderr with path redaction; there is no external error-reporting service receiving telemetry.

The `export_csv` binary redacts the **whole error chain** at its exit point, because the layers underneath are not ours: polars embeds the absolute path in its own message, and `scan_parquet` is lazy, so a missing or unreadable batch fails at `collect()` — outside every context that had been redacted. Redacting only the contexts authored by this repo would not be enough.

Sources: [src/main.rs:36-50](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L36-L50), [src/main.rs:71-98](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L71-L98), [src/main.rs:172-178](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs#L172-L178)

## Conclusion
The privacy and redaction mechanisms in `gaming-telemetry` prioritize the isolation of hardware telemetry from the user's personal file system. By combining proactive path redaction with a hardware-only data collection strategy, the system ensures that performance data can be shared for SNN training without exposing sensitive workstation identifiers.

Sources: [src/privacy.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/privacy.rs), [src/main.rs](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/src/main.rs), [README.md](https://github.com/rmems/gaming-telemetry/blob/ea6dc6dda8b7ab1510758e0d9bb586fe9dfc9ee1/README.md)


## Core Features

### NVML GPU Sensor Polling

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
