# gaming-telemetry

![A simplified desktop workstation, angular game controller silhouette, and adjacent CPU and GPU sensor traces](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/gaming-telemetry?branch=main)

High-frequency GPU/CPU telemetry for neuromorphic / SNN training (optimized for **RTX 5080** max-settings play sessions). Game-agnostic NVML + Linux sensors → Parquet batches.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Original overview revision** | `d4ec48e` |
| **Repo** | https://github.com/rmems/gaming-telemetry |
| **Live wiki** | https://github.com/rmems/gaming-telemetry/wiki |
| **Cubic AI Wiki** | https://www.cubic.dev/wiki/rmems/gaming-telemetry |
| **Local export** | `rmems-gaming-telemetry-wiki-v1.md` |

## Attribution

- **Maintained by:** Grok Build: Grok 4.5 (high)
- **Primary outline source:** Cubic AI Wiki — https://www.cubic.dev/wiki/rmems/gaming-telemetry
- **Local export used for this mirror:** `rmems-gaming-telemetry-wiki-v1.md` (downloaded from Cubic; intro page [p-intro](https://www.cubic.dev/wiki/rmems/gaming-telemetry?page=p-intro))
- **Package source of truth:** https://github.com/rmems/gaming-telemetry @ `d4ec48e`

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Introduction to Gaming Telemetry](Introduction-to-Gaming-Telemetry) | |
| [Prerequisites & System Requirements](Prerequisites-and-System-Requirements) | |
| [Quick Start Guide](Quick-Start-Guide) | |
| [Operator Checklist & Games](Operator-Checklist-and-Games) | |
| [High-Level Architecture](High-Level-Architecture) | |
| [Neuromorphic Concept Mapping](Neuromorphic-Concept-Mapping) | |
| [Polling Loop Design](Polling-Loop-Design) | |
| [Session Manifest and Timing Quality](Session-Manifest) | `session_manifest.json` sidecar, stale-temp sweep, timing percentiles |
| [CI and Quality](CI-and-Quality) | GitHub Actions jobs, MSRV pin guard, coverage, CodeRabbit, agent setup |
| [Privacy and Redaction Mechanisms](Privacy-and-Redaction-Mechanisms) | |
| [NVML GPU Sensor Polling](NVML-GPU-Sensor-Polling) | |
| [NVML GPU Sensor Polling (Part 2)](NVML-GPU-Sensor-Polling-Part-2) | |

## All pages

- [Introduction to Gaming Telemetry](Introduction-to-Gaming-Telemetry)
- [Prerequisites & System Requirements](Prerequisites-and-System-Requirements)
- [Quick Start Guide](Quick-Start-Guide)
- [Operator Checklist & Games](Operator-Checklist-and-Games)
- [High-Level Architecture](High-Level-Architecture)
- [Neuromorphic Concept Mapping](Neuromorphic-Concept-Mapping)
- [Polling Loop Design](Polling-Loop-Design)
- [Privacy and Redaction Mechanisms](Privacy-and-Redaction-Mechanisms)
- [NVML GPU Sensor Polling](NVML-GPU-Sensor-Polling)
- [NVML GPU Sensor Polling (Part 2)](NVML-GPU-Sensor-Polling-Part-2)
- [CPU Hardware Monitoring](CPU-Hardware-Monitoring)
- [RAPL Energy Metrics](RAPL-Energy-Metrics)
- [Session Labeling System](Session-Labeling-System)
- [Signal Replay Pipeline](Signal-Replay-Pipeline)
- [Parquet Batch Writer](Parquet-Batch-Writer)
- [Parquet Output Schema](Parquet-Output-Schema)
- [CSV Export Format](CSV-Export-Format)
- [Data Batching Mechanism](Data-Batching-Mechanism)
- [DuckDB Query Integration](DuckDB-Query-Integration)
- [Main Collector Application](Main-Collector-Application)
- [Export CSV Utility](Export-CSV-Utility)
- [Query Helper Utility](Query-Helper-Utility)
- [Neuromorphic SNN Training Use Case](Neuromorphic-SNN-Training-Use-Case)
- [Training Mixes & Grouping](Training-Mixes-and-Grouping)
- [Compiling from Source](Compiling-from-Source)
- [Execution Context & Permissions](Execution-Context-and-Permissions)
- [Workstation Setup RTX 5080](Workstation-Setup-RTX-5080)
- [Troubleshooting Collection Issues](Troubleshooting-Collection-Issues)
- [Customizing Polling Intervals](Customizing-Polling-Intervals)
- [Adding New Games and Labels](Adding-New-Games-and-Labels)
- [Extending Telemetry Metrics](Extending-Telemetry-Metrics)
- [Session Manifest and Timing Quality](Session-Manifest)
- [CI and Quality](CI-and-Quality)

## Quick signals map

- **Excitatory:** PCIe floods, power/clock spikes, VRAM allocation jumps
- **Inhibitory:** thermal / power throttle bitmasks
- **State / momentum:** fan speed, absolute VRAM usage

## Sources

- Package: https://github.com/rmems/gaming-telemetry @ `d4ec48e`
- Cubic AI Wiki: https://www.cubic.dev/wiki/rmems/gaming-telemetry
- Local dump: `rmems-gaming-telemetry-wiki-v1.md` (Cubic export)
- Mirrored by: Grok Build: Grok 4.5 (high)

---

*Last updated: 2026-09-16*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/gaming-telemetry) · local export `rmems-gaming-telemetry-wiki-v1.md` · package tip `d4ec48e` (main @ 0.1.0)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/gaming-telemetry/tree/2df6620b646c0a586e91b4e22045452d2450d4a3).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/gaming-telemetry?branch=main).
- [Windows capture bundle](Windows-Capture-Bundle).
