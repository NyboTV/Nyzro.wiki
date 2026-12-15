# Nyzro Wiki

Welcome to the official documentation for **Nyzro (`v0.2.4`)** — a pure-Rust bit-exact `.nzo` desktop archiver & CLI, a **Zero-Disk Game VFS, AI Runtime & serverless `.nyzd` binary delta patch SDK**, and a **100% royalty-free standalone `.nzo` unpacker**.

---

## Three Core Components

1. **Nyzro Desktop Studio & CLI (`NyzroStudio.exe` / `nyzro`)**
   * Opens and converts `.zip`, `.rar` (RAR4/RAR5), `.7z`, `.tar*`, `.gz`, `.zst`, `.xz`, `.bz2`, and `.nzo`.
   * Bit-exact domain preprocessing (`DirectX BC1-BC7`, `BCJ2` executables, image/audio/tensor transforms, FastCDC deduplication).
   * **AI Model Shrinker Tab (`nyzro-ml`):** Lossless GPU VRAM compression for `.safetensors`, `.gguf`, and `.onnx` models (`-30%` to `-65%` VRAM, `Cosine = 1.000000`, fused Vulkan GEMV).
   * **Data Integrity Built In:** `2x SHA-256` verify-on-write, optional `AES-256-GCM + Argon2id` encryption (with encrypted filenames), and **Reed-Solomon self-healing parity** (`3%` default in Studio GUI, `0–50%` configurable).
   * **Hardware Calibration (`calibrate`):** Measures drive read/write throughput, CPU scaling, and GPU compute once instead of relying on static defaults.
   * **100% Free Forever for Personal Use:** Zero nag screens, zero trial popups, no account, and no license key required.

2. **Zero-Disk Game VFS, AI Runtime & `.nyzd` Delta Patch SDK (`nyzro_sdk` / `@nyeo/nyzro-sdk`)**
   * Mount compressed `.nzo` asset bundles directly into RAM in **< 1 ms (`0.40–1.12 ms`)** with zero temporary folders extracted on disk.
   * Verified across **10 live engine & language runtimes** (Unity 6, Godot 4.8 .NET, Ren'Py, LÖVE2D, C/C++17, C# .NET, Python, Node.js/Electron, Safe Rust, Go) — streaming up to **`1,077.5 MiB/s`** with **`0` dropped 120-FPS frames** (`+0.035–0.121 ms` p99 on RTX 4060).
   * Verified in a live `1.18 GiB` **Unity 6 3D URP** game build: `-37.13%` smaller export (`744.73 MiB`), `16 ms` live load, and a `4 KiB` bundle update turned into a **`66.3 KiB` `.nyzd` patch** (`99.99%` bandwidth saved).
   * Serverless binary `.nyzd` updates deploy on static hosts (`GitHub Releases`, `itch.io`, `MEGA`, `Patreon`, `Cloudflare R2`, `S3`) without running a patch server.
   * **30-Day Free Local Evaluation + Free Community Tier (`€0` under `€50k` LTM)**, flexible offline Ed25519 licensing for commercial shipping, **0% royalties**, zero cloud DRM, and zero telemetry.

3. **Free Standalone `.nzo` Unpacker & Rescuer (`nyzro-unpack` / `nyzro_unpack.dll/.so/.h`)**
   * **100% royalty-free for personal AND commercial integration** (no license keys, no fees) to extract, list, SHA-256 verify, and Reed-Solomon repair `.nzo` archives in file managers, launchers, mod managers, or OS integrations.
   * Prebuilt bundles available for Windows x64 (`5.23 MiB`), Linux x64 (`3.79 MiB`), and Android ARM64/ARMv7 (`3.12 MiB`). → [`nyzro-unpack/README_UNPACK.md`](https://github.com/NyboTV/Nyzro/blob/main/nyzro-unpack/README_UNPACK.md)

---

## Quick Installation

* **Windows Installer, Portable, SDK & Free Unpacker:** Download from [GitHub Releases (`v0.2.4`)](https://github.com/NyboTV/Nyzro/releases/latest)
* **Windows (Scoop — Auto-Updated):**
  ```powershell
  scoop bucket add nyeo https://github.com/NyboTV/scoop-nyeo
  scoop install nyeo/nyzro
  ```
* **Windows (WinGet):** Initial package manifest PR `#505200` passed Microsoft Azure validation and awaits final moderator merge (`winget install Nyeo.Nyzro`).
* **Linux x64 & macOS Apple Silicon (SHA-256 verified):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/NyboTV/Nyzro/main/scripts/install.sh | sh
  ```
* **Node.js / TypeScript / Electron / RPG Maker MZ SDK (Verified Provenance):**
  ```bash
  npm install @nyeo/nyzro-sdk
  ```

---

## Platform Matrix

| Platform | Status | Notes |
|---|---|---|
| **Windows x64** | Prebuilt & Hardware-Verified | Setup installer, Portable `.nzo`/`.zip`, Studio GUI, CLI, Explorer integration, GPU-enabled `nyzro_sdk.dll`, free `nyzro-unpack` |
| **Linux x64** | Prebuilt (CI-Built & Tested) | `nyzro`, `NyzroStudio`, `libnyzro_sdk.so`, free `nyzro-unpack` (CPU-only `--no-default-features`) |
| **macOS ARM64** | Prebuilt (CI-Built & Tested) | Apple Silicon binaries (`unsigned`), CLI, Studio, `libnyzro_sdk.dylib` |
| **Android ARM64 / ARMv7** | Prebuilt SDK & Unpacker `.so` (CI-Built) | CPU-only `libnyzro_sdk.so` + native `Java_eu_nyeo_nyzro_NyzroSdk_*` JNI + free `libnyzro_unpack.so` |
| **iOS & Consoles (PS5/Xbox/Switch)** | Enterprise NDA | Custom static libraries on studio request via `info@nyeo.eu` |

---

## SmartScreen & Checksum Verification

Early Windows preview installers are not yet Authenticode code-signed, so Windows Defender SmartScreen may display *"Unknown publisher"* on first launch. Download exclusively from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases) and verify digests against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Nyzro-Setup-0.2.4-x64.exe -Algorithm SHA256
# Expected v0.2.4 Setup SHA-256:
# 93aec5281b6260f02dd273419e9c582dc5b782efaf107558f6a6dbf3a39a6725
```

---

## Navigation

* [[Desktop Studio & CLI|Desktop-Studio-and-CLI]]
* [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]]
* [[Benchmarks & Methodology|Benchmarks-and-Methodology]]
* [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
