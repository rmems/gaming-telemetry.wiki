# CI and Quality

CI runs on GitHub Actions (`.github/workflows/ci.yml`) on push and PRs to `main`. Toolchain and actions are pinned; the Rust toolchain is **1.98.0** (Cargo.toml `rust-version`, `rust-toolchain.toml` `channel`, `RUST_TOOLCHAIN` in the `.agents/setup` script, and every workflow job's `toolchain:` pin), and a CI guard parses the workflow as YAML and fails the `fmt` job if any of them drift apart.

## Jobs

| Job | Steps |
| :--- | :--- |
| `fmt` | `cargo fmt --all -- --check`, plus the MSRV pin-drift guard |
| `clippy` | `cargo clippy --locked --all-targets --all-features -- -D warnings` (the optional `query` code is linted too) |
| `check-strict` | `cargo check --locked` (default features) and strict `RUSTFLAGS="-D warnings" cargo check --locked --all-features` |
| `test` | `cargo test --locked` **and** `cargo test --locked --all-features` (both configurations — `--all-features` alone never builds the tests for the default no-`query` build that operators actually run), then `cargo install grcov --locked --force`, grcov to `lcov.info` (ignoring `build.rs`), a check that `lcov.info` is non-empty and has no `build.rs` entry, and the Codecov upload |
| `build` | `cargo build --locked --release` (default features) and `cargo build --locked --all-features --bin gaming-telemetry --bin export_csv --bin query`; `rustsec/audit-check` (non-blocking, `continue-on-error`) |

`Cargo.lock` is committed, GitHub Actions are SHA-pinned, and builds run with `--locked` for reproducibility.

## Quality Gates

- **Qodana**: removed after the JetBrains Cloud membership expired. It was added briefly and then deleted; no Qodana configuration remains.
- **DeepSource**: Rust and secrets analyzers enabled (`.deepsource.toml`).
- **Coverage**: grcov branch coverage uploaded to Codecov (`fail_ci_if_error: false`). `codecov.yml` sets the project target to `auto`, the patch target to 80%, and ignores `build.rs`.
- **CodeRabbit**: `.coderabbit.yaml` runs automatic reviews (chill profile, no request-changes, skips drafts and `target/`) with path instructions for Rust, `Cargo.toml`, `build.rs` and workflows, plus clippy, actionlint, yamllint and markdownlint.
- **Manifest tests**: the session-manifest failure branches (stale temporary sweep, atomic write) have dedicated test coverage (`src/manifest_failure_tests.rs`).

## Agent setup

`AGENTS.md` is the guide for coding agents: layout, toolchain, the CI commands, and repo conventions (unmeasured sensor columns are null, never `0`). `.agents/setup` is the Amp orb setup script (Debian 12, CPU only, safe to re-run); it installs the C/C++ build packages and Rust 1.98.0, then runs `cargo fetch --locked`, and its `RUST_TOOLCHAIN` value is part of the CI pin check above.

Sources: [AGENTS.md](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/AGENTS.md), [.agents/setup](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/.agents/setup), [codecov.yml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/codecov.yml), [.coderabbit.yaml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/.coderabbit.yaml), [.github/workflows/ci.yml](https://github.com/rmems/gaming-telemetry/blob/d4ec48ef8d0ae44ff4d421a34b75217433ea27b3/.github/workflows/ci.yml)
