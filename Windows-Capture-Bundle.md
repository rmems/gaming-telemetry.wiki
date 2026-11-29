# Windows capture bundle

Download the `gaming-telemetry-windows-x64-<commit>.zip` artifact from a successful Windows capture bundle workflow on `main`. The extracted directory contains:

| File | Role |
|---|---|
| `gaming-telemetry.exe` | Collector |
| `gaming-telemetry-cpu-sidecar.exe` | Self-contained LibreHardwareMonitor CPU sidecar |
| `install-windows-deps.ps1` | Verifies the pinned PawnIO installer hash before running setup |

Keep the collector and sidecar together. The capture machine can run the bundled programs without installing Rust or the .NET SDK. Follow the repository instructions to install PawnIO once, restart if requested, and launch the collector in an elevated PowerShell for CPU hardware readings. The sidecar inherits that token. The Windows CI smoke test exercises the extracted bundle on a runner without the driver. Live hardware capture requires the driver and actual sensors.

[Successful Windows bundle run](https://github.com/rmems/gaming-telemetry/actions/runs/46115809006) | [Download and launch instructions](https://github.com/rmems/gaming-telemetry/blob/2df6620b646c0a586e91b4e22045452d2450d4a3/README.md) | [Build and verification workflow](https://github.com/rmems/gaming-telemetry/blob/2df6620b646c0a586e91b4e22045452d2450d4a3/.github/workflows/windows-bundle.yml) | [PawnIO setup script](https://github.com/rmems/gaming-telemetry/blob/2df6620b646c0a586e91b4e22045452d2450d4a3/scripts/install-windows-deps.ps1)
