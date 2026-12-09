# ThirdOS™ — Sovereign Local AI Runtime & Hardware

**Built by Coinbot Trade LLC (dba Empirecli Technologies)**
[thirdos.com](https://thirdos.com) · [empirecli.com](https://empirecli.com) · [empirecli.dev](https://empirecli.dev) · [Support](https://thirdos.com/support)

---

### What We Build

We engineer **zero-dependency, local-first AI runtimes and plug-and-play hardware** so developers, researchers, and organizations can run persistent AI workloads on consumer metal with zero cloud subscriptions and zero telemetry.

- **`thirdos-pulse`** — Persistent NVMe KV-cache slabs, 40-shard Merkle self-healing memory, 24-bit Layered Color Topic-QR lineage, and a 6-Band shared-memory FDM Spire Bus (`/dev/shm/pulse_bus`) with dual-slot GPU scheduling.
- **RigForge 3D** ([thirdos.com/rigforge](https://thirdos.com/rigforge/)) — Interactive 3D local-AI workstation configurator wired to authorized U.S. hardware distribution (TD SYNNEX Partner `#812389`).
- **ThirdOS™ Field Drives** ([thirdos.com/shop](https://thirdos.com/shop)) — Pre-imaged, SHA-256-verified bootable USB-C / NVMe drives shipped ready to run offline out of the box.

---

### Measured Bare-Metal Benchmarks
*Measured on consumer hardware: 2016 AMD RX 480 (8 GB) · Ryzen 5 3600 · PCIe Gen 3 NVMe · Linux*

| Subsystem | Measured Result |
|---|---|
| Exact-Hit RAM Recall (0% GPU) | **0.048 ms** |
| 40-Shard Merkle Integrity Collapse | **34.7 µs** |
| 24-Bit Layered Color QR Decode | **0.25 ms** |
| Persistent NVMe KV Restore (256 MB slab) | **~507 ms** |
| Dual-Slot Concurrent GPU Batch (`-np 2`) | **1.82× throughput** (`41.05 tok/s` combined) |
| Self-Heal Shard I/O Overhead | **1/40th** of full slab |

---

### Licensing & Contact

Our open-source repositories are **dual-licensed** by **Coinbot Trade LLC**:
- **Open Source:** GNU AGPLv3 (free for personal, research, and AGPL-compliant open-source use)
- **Commercial / OEM / Air-Gapped Enterprise License:** Contact `jake@coinbot.trade` or visit [thirdos.com/support](https://thirdos.com/support)
