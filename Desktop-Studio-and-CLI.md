# Desktop Studio & CLI Reference (`.nzo` — `v0.2.4`)

Nyzro pairs a native pure-Rust desktop interface (`NyzroStudio.exe`) with an automation-friendly CLI (`nyzro.exe`) and a royalty-free standalone unpacker (`nyzro-unpack`). Personal, non-commercial use is **100% free forever** with zero nag screens or keys.

---

## 1. Desktop Studio Highlights

* **Sidebar Views:** **Explorer**, **Create Archive** (`Pack`), **Extract** (`Unpack`), **Media Shrink**, **AI Model Shrinker** (lossless GPU VRAM compression for `.safetensors`, `.gguf`, and `.onnx` models), **Drive Optimizer** *(Coming Soon)*, plus Expert-mode **Inspect**, **Analyze**, **Benchmarks**, and **Settings**.
* **12 Built-In Languages & Themes:** English default + fallback alongside `DE`, `ES`, `FR`, `IT`, `PT`, `NL`, `PL`, `TR`, `SV`, `CS`, and `RU`, plus Dark / Light / Auto themes and **Simple** vs. **Expert** views.
* **Explorer & Archive Browser:** Integrated browser with Mouse4/Mouse5 Back & Forward navigation, plus an **In-Archive Text / Hex Preview** and **EXE Safety Guard** modal before running temporarily extracted executables.
* **Windows Explorer Right-Click Menu:** Per-user `HKCU` registration (no admin required) for `Quick Pack`, `Extract Here`, `Extract to Subfolder` (with double-nesting prevention), `Verify`, and `Convert to .nzo` using a compact progress window with Pause, Cancel, throughput, and ETA.
* **Hardware Calibration (`Calibrate`):** Benchmarks local NVMe/SSD/HDD speed, CPU thread scaling knee, RAM budget, and Vulkan/DX12 GPU compute speed so thread and buffer settings match your system.
* **Game Mode Auto-Throttle:** Enabled by default in Desktop Studio (`25%` CPU cap when fullscreen games/presentations are detected); off by default in CLI.
* **Opt-In Media Shrink (`--media-optimize`):** Dedicated standalone tab and optional pre-pack optimizer for already-compressed media (`.mp4`, `.mkv`, `.mov`, `.webm`, `.jpg`, `.jpeg`, `.webp`), replacing entries only when output saves at least `5%`.

---

## 2. Compression Profiles & Supported Formats

| Profile | CLI Flag | Best For | Behavior |
|---|---|---|---|
| **Fast** | `-p fast` | Daily backups, quick sharing | Maximum throughput, ultra-fast unpack, fast-skip on incompressible media |
| **Optimal** *(Recommended)* | `-p optimal` | Balanced everyday archiving | Domain transforms (`BC1-BC7`, `BCJ2`, tensors/audio) + adaptive Zstd/LZMA2 |
| **Max** | `-p max` | Deep cold archival | Maximum density (smaller than `7-Zip -mx9` on tested game, Silesia, and Linux source corpora) |
| **Game-VFS** | `-p game-vfs` | Game asset streaming & `.nyzd` diffs | `2 MiB` micro-solid blocks tuned for `< 1 ms` mount and `1+ GiB/s` random reads |

* **Supported Foreign Formats (`open`, `unpack`, `convert`):** `.zip`, `.rar` (RAR4/RAR5), `.7z`, `.tar`, `.tar.gz`, `.tar.zst`, `.tar.xz`, `.tar.bz2`, `.gz`, `.zst`, `.xz`, and `.bz2` (including password-protected archives via `--source-password` / `--source-password-env`).
* **Free Standalone Unpacker (`nyzro-unpack`):** Extract, list, verify, and Reed-Solomon repair `.nzo` archives on any machine with zero installation or commercial license requirements. → [`nyzro-unpack/README_UNPACK.md`](https://github.com/NyboTV/Nyzro/blob/main/nyzro-unpack/README_UNPACK.md)

---

## 3. Data Integrity, Auto-Repair & Security

* **SHA-256 Verify-on-Write (`--verify`):** `full` (default 2x verification: in-memory + disk readback), `ram` (in-memory only), or `skip`.
* **Reed-Solomon Self-Healing Parity (`--recovery-percent`):** `0–50%` embedded parity (**`3%` default in Studio GUI**, `0%` default in CLI). Corrupt blocks (including encrypted + FEC archives) are automatically repaired during `unpack` or `verify --repair` without separate `.par2` files.
* **Encryption:** Authenticated `AES-256-GCM` with `Argon2id` (`64 MiB` default KDF) and optional `--encrypt-headers` to hide filenames and manifests.
* **Archive Attack Guards:** Automatic zip-bomb expansion guard (`--max-expansion-ratio 1000`), path-traversal blocking (`../`), and symlink escape protection (`--allow-symlinks` off by default).

---

## 4. Essential CLI Cheat Sheet

All commands support `--json` for backup scripts and automation:

```powershell
# Pack with Optimal profile, 2x SHA-256 verify, 3% Reed-Solomon parity, and 4 GiB volume split
nyzro pack .\Assets -o .\Assets.nzo -p optimal --verify full --recovery-percent 3 --split-mb 4096

# Selective unpack with Smart Extract (avoids double-nested root folders)
nyzro unpack .\Assets.nzo -o .\Restored --filter "docs/*" --smart-extract

# Inspect container headers, codecs, transforms & ratios in O(1)
nyzro list .\Assets.nzo --long
nyzro inspect .\Assets.nzo

# Verify SHA-256 integrity and repair minor corruption via Reed-Solomon
nyzro verify .\Assets.nzo --repair

# Convert existing archives (.zip, .rar, .7z, .tar*, .zst, .xz, .gz, .bz2) to .nzo
nyzro convert .\LegacyPack.rar -o .\Assets.nzo -p optimal

# Build and apply serverless .nyzd binary delta patches
nyzro diff .\Build_v1.nzo .\Build_v2.nzo -o .\Update_v1_to_v2.nyzd
nyzro patch .\Build_v1.nzo .\Update_v1_to_v2.nyzd -o .\Build_v2.nzo

# AI Model Shrinker: Pack, inspect & GPU-benchmark .safetensors / .gguf / .onnx models
nyzro ml-pack .\model.safetensors -o .\model.nzo --mode max --password secret --recovery-percent 3
nyzro ml-inspect .\model.nzo --password secret --json
nyzro ml-bench .\model.nzo --password secret --reps 20

# Hardware calibration & Explorer context menu registration
nyzro calibrate --save
nyzro analyze .\SomeTexture.dds
nyzro register-shell
```

---

[[Home]] · [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]] · [[Benchmarks & Methodology|Benchmarks-and-Methodology]] · [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
