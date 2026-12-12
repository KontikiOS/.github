# KontikiOS - The device belongs to its owner, not its manufacturer.

**KontikiOS** is an open-source effort to build a minimal, owner-controlled native **Debian GNU/Linux ARM64** operating system for the **ONYX BOOX Kon-Tiki 2** (`Kon_Tiki2`, Qualcomm SDM636, 7.8" `ED078KH4` E-Ink panel).

> [!IMPORTANT]
> **Status:** KontikiOS is in active hardware/EDL research and early mainline Linux `6.12` RAM-only bring-up. It preserves the factory Qualcomm boot chain (`PBL`, `XBL`, `ABL`, stock `recovery`, both `GPT`s, and calibration partitions) and is **not yet an end-user installable OS**.

## Repositories

| Repository | Purpose | Current Status |
|---|---|---|
| [`kontikios`](https://github.com/KontikiOS/kontikios) | System architecture, roadmap, Debian 13 feasibility, open research questions, safety invariants | Architecture & planning |
| [`hw-discovery`](https://github.com/KontikiOS/hw-discovery) | Hardware specs, DT census, partition layout, E-Ink/OTA reverse engineering, read-only ADB/OTA tools | **M0 & M1 Complete** |
| [`edl-discovery`](https://github.com/KontikiOS/edl-discovery) | Standalone Qualcomm EDL (`05c6:9008`) Sahara/Firehose research, `QC_SDM636.bin` alternative (`fhprg_bqx2_peek.bin`), full eMMC backup/verify, and bounded 4 KiB write/restore validation | **Read, Backup & Bounded Write/Restore Verified** (`Full Device Restore` `UNVERIFIED`) |
| [`kernel`](https://github.com/KontikiOS/kernel) | Experimental Linux `6.12` RAM-only bring-up, configs, review DTS, early-boot diagnostics | **M2 In Progress** (device reached `start_kernel` entry; `/init` trapped at `05c6:900e`) |

## Long-Term Design Principles

- Native Debian userspace without Android Framework / Binder
- Dedicated E-Ink damage/waveform architecture (`kon-display` / `kon-epdd` / `KonRender`)
- Native apps (`kon-apps`), Rust SDK (`kon-sdk` / `KonSDK`), and optional Wayland compatibility (`kon-wayland`)
- Optional self-hosted, manual-by-default library sync (`kon-sync` / `KonSync`) with zero cloud lock-in
- Safe installation and recoverable updates (`konctl`) gated on verified full-device recovery infrastructure
# Licensing

The original organization profile text is licensed under CC-BY-SA-4.0; see
[`LICENSE`](../LICENSE).
