# Nyzro Wiki

Welcome to the official documentation for **Nyzro (`v0.2.0`)** — a pure-Rust bit-exact `.nzo` desktop archiver & CLI plus a **Zero-Disk Game VFS & serverless `.nyzd` binary delta patch SDK**.

---

## Two Core Products

1. **Nyzro Desktop Studio & CLI (`NyzroStudio.exe` / `nyzro`)**
   * Opens and converts `.zip`, `.rar` (RAR4/RAR5), `.7z`, `.tar*`, `.gz`, `.zst`, `.xz`, `.bz2`, and `.nzo`.
   * Bit-exact domain preprocessing (`DirectX BC1-BC7`, `BCJ2` executables, image transforms, FastCDC deduplication).
   * **Data Integrity Built In:** `2x SHA-256` verify-on-write, optional `AES-256-GCM + Argon2id` encryption (with encrypted filenames), and **Reed-Solomon self-healing parity** (`3%` default in Studio GUI, `0–50%` configurable).
   * **Hardware Calibration (`calibrate`):** Measures drive read/write throughput, CPU scaling, and GPU compute once instead of relying on static defaults.
   * **100% Free Forever for Personal Use:** Zero nag screens, zero trial popups, no account, and no license key required.

2. **Zero-Disk Game VFS & `.nyzd` Delta Patch SDK (`nyzro_sdk`)**
   * Mount compressed `.nzo` asset bundles directly into RAM in **< 1 ms (`0.40–1.12 ms`)** with zero temporary folders extracted on disk.
   * Verified in a live `1.18 GiB` **Unity 6 3D URP** game build: `-37.13%` smaller export (`744.73 MiB`), `16 ms` live load, and a `4 KiB` bundle update turned into a **`66.3 KiB` `.nyzd` patch** (`99.99%` bandwidth saved).
   * Serverless binary `.nyzd` updates deploy on static hosts (`GitHub Releases`, `itch.io`, `MEGA`, `Cloudflare R2`, `S3`) without running a patch server.
   * **30-Day Free Local Evaluation**, offline Ed25519 licensing for commercial shipping, **0% royalties**, zero cloud DRM, and zero telemetry.

---

## Quick Installation

* **Windows Installer & Portable:** Download from [GitHub Releases (`v0.2.0`)](https://github.com/NyboTV/Nyzro/releases/latest)
* **Windows (Scoop):**
  ```powershell
  scoop bucket add nyeo https://github.com/NyboTV/scoop-nyeo
  scoop install nyzro
  ```
* **Windows (WinGet):** Package manifest PR `#505200` passed validation and awaits final merge (`winget install Nyeo.Nyzro`).
* **Linux x64 & macOS Apple Silicon (SHA-256 verified):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/NyboTV/Nyzro/main/scripts/install.sh | sh
  ```
* **Node.js / TypeScript / Electron / RPG Maker MZ SDK:**
  ```bash
  npm install @nyeo/nyzro-sdk
  ```

---

## Platform Matrix

| Platform | Status | Notes |
|---|---|---|
| **Windows x64** | Prebuilt & Hardware-Verified | Setup installer, Portable bundle, Studio GUI, CLI, Explorer integration, GPU-enabled `nyzro_sdk.dll` |
| **Linux x64** | Prebuilt (CI-Built & Tested) | `nyzro`, `NyzroStudio`, `libnyzro_sdk.so` (CPU-only `--no-default-features`) |
| **macOS ARM64** | Prebuilt (CI-Built & Tested) | Apple Silicon binaries (`unsigned`), CLI, Studio, `libnyzro_sdk.dylib` |
| **Android ARM64 / ARMv7** | Prebuilt SDK `.so` (CI-Built) | CPU-only `libnyzro_sdk.so` + native `Java_eu_nyeo_nyzro_NyzroSdk_*` JNI |
| **iOS & Consoles** | Enterprise NDA | Custom static libraries on studio request via `info@nyeo.eu` |

---

## SmartScreen & Checksum Verification

Early Windows preview installers are not yet Authenticode code-signed, so Windows Defender SmartScreen may display *"Unknown publisher"* on first launch. Download exclusively from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases) and verify digests against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Nyzro-Setup-0.2.0-x64.exe -Algorithm SHA256
# Expected v0.2.0 Setup SHA-256:
# 7a39d0ab47ba825945642cf362ff1579b0ab4e71302f42063c252be93f0fc94e
```

---

## Navigation

* [[Desktop Studio & CLI|Desktop-Studio-and-CLI]]
* [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]]
* [[Benchmarks & Methodology|Benchmarks-and-Methodology]]
* [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
