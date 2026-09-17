# CI and Quality

CI runs on GitHub Actions (`.github/workflows/ci.yml`) on push and PRs to `main`. Toolchain and actions are pinned; the Rust toolchain is **1.98.0** (Cargo.toml `rust-version`, `rust-toolchain.toml` `channel`, and every workflow job's `toolchain:` pin), and a CI guard parses the workflow as YAML and fails the `fmt` job if any pin drifts from Cargo.toml.

## Jobs

| Job | Steps |
| :--- | :--- |
| `fmt` | `cargo fmt --all -- --check`, plus the MSRV pin-drift guard |
| `clippy` | `cargo clippy --locked --all-targets --all-features -- -D warnings` (the optional `query` code is linted too) |
| `check-strict` | `cargo check --locked` (default features) and strict `RUSTFLAGS="-D warnings" cargo check --locked --all-features` |
| `test` | `cargo test --locked` **and** `cargo test --locked --all-features` (both configurations — `--all-features` alone never builds the tests for the default no-`query` build that operators actually run), grcov → `lcov.info` → Codecov upload |
| `build` | `cargo build --locked --release` (default features) and `cargo build --locked --all-features --bin gaming-telemetry --bin export_csv --bin query`; `rustsec/audit-check` (non-blocking, `continue-on-error`) |

`Cargo.lock` is committed, GitHub Actions are SHA-pinned, and builds run with `--locked` for reproducibility.

## Quality Gates

- **Qodana**: removed after the JetBrains Cloud membership expired. It was added briefly and then deleted; no Qodana configuration remains.
- **DeepSource**: Rust and secrets analyzers enabled (`.deepsource.toml`).
- **Coverage**: grcov branch coverage uploaded to Codecov (`fail_ci_if_error: false`).
- **Manifest tests**: the session-manifest failure branches (stale temporary sweep, atomic write) have dedicated test coverage (`src/manifest_failure_tests.rs`).
