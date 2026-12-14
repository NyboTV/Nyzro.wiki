# Verified Benchmarks & Methodology (`v0.2.0`)

All measurements below were captured side-by-side on Windows 11 x64 (`26200`) with an **Intel Core i7-13700F** (24 logical threads), **NVIDIA GeForce RTX 4060**, `31.8 GiB` RAM, and local NVMe SSD using `nyzro.exe --no-calibration --verify full` (2x SHA-256 Verify-on-Write). Reproducible via [`scripts/benchmark_reproduce.py`](https://github.com/NyboTV/Nyzro/blob/main/scripts/benchmark_reproduce.py).

---

## 1. Standard & Game-Asset Corpora

*(3-run medians reported where noted; heavy `nyzro max`, `7-Zip 26.01 -mx9`, `enwik8`, `linux-6.12.tar`, and single-archive `Silesia` passes are 1-run concurrent passes. Units: `1 MiB = 1,048,576 B`.)*

### Game Files — *Farming Simulator 25* `.dds`/`.shapes`/`.i3d`/`.xml` (`260.81 MiB`, 173 files)

| Tool / Profile | Runs | Archive Size | Ratio | Pack Time | Unpack Speed |
|---|---:|---:|---:|---:|---:|
| **`nyzro max`** | 1 | **149.73 MiB** | **57.41%** | 59.88 s | 127.0 MiB/s |
| **`nyzro optimal`** | 3 | **149.97 MiB** | **57.50%** | **10.86 s** | **372.1 MiB/s** |
| `7-Zip 26.01 -mx9` | 1 | 151.79 MiB | 58.20% | 34.69 s | 128.8 MiB/s |
| `7-Zip 26.01 -mx5` | 3 | 152.03 MiB | 58.29% | 13.21 s | 209.4 MiB/s |
| **`nyzro game-vfs`** | 3 | **156.45 MiB** | **59.99%** | **3.22 s** | **902.4 MiB/s** |
| **`nyzro fast` (full verify)** | 3 | **156.96 MiB** | **60.18%** | **1.59 s** | **919.1 MiB/s** |
| `WinRAR 7.23 -m5 -s` | 3 | 158.69 MiB | 60.85% | 6.96 s | 331.4 MiB/s |
| `WinRAR 7.23 -m3` | 3 | 158.72 MiB | 60.86% | 3.59 s | 401.5 MiB/s |

### Mixed Files (Silesia, `202.12 MiB`), Text (`enwik8`, `95.37 MiB`) & Linux Source (`linux-6.12.tar`, `1,474.48 MiB`)

* **Silesia (`202.12 MiB`):** `nyzro max` **42.54 MiB** (`32.21 s`) and `nyzro optimal` **46.10 MiB** (`17.44 s`, `205.3 MiB/s` unpack) vs `7-Zip -mx9` `46.43 MiB` (`43.48 s`) and `WinRAR -m5 -s` `50.66 MiB`. `nyzro fast` packs in **1.09 s** (`56.83 MiB`, `588.6 MiB/s` unpack).
* **Native Binary (`rust-lld.exe`, `208.37 MiB`):** `nyzro max` **31.10 MiB** vs `7-Zip -mx9` `31.38 MiB`; `nyzro optimal` **32.75 MiB** (`25.79 s`, 3-run) vs `7-Zip -mx5` `34.89 MiB` (`35.45 s`).
* **`enwik8` (`95.37 MiB`):** `7-Zip -mx9` `23.65 MiB` (`70.75 s`) vs `nyzro max` `23.84 MiB` (`21.52 s`, `3.29x` faster); `nyzro optimal` `26.33 MiB` (`7.39 s`, `279.2 MiB/s` unpack).
* **`linux-6.12.tar` (`1,474.48 MiB`):** `nyzro max` **132.87 MiB** (`4,375.6 MiB` RAM) vs `7-Zip -mx9` `134.44 MiB` (`14,982.8 MiB` RAM); `nyzro optimal` **147.27 MiB** (`52.93 s`) vs `WinRAR -m5 -s` `150.99 MiB`.

---

## 2. Live Unity 6 3D URP Build, Zero-Disk VFS & `.nyzd` Delta Patches

* **Live Unity 6 (`6000.0.85f2`) 3D URP Full Game:** Total playable build folder dropped from `1,184.49 MiB` to **`744.73 MiB` (`-37.13%`)**; `960.55 MiB` of 3D world assets compressed to **`460.43 MiB` (`-52.07%`)**, mounted zero-disk in **`16 ms`** end-to-end (`0.73 ms` SDK mount / **`1,686.9 MiB/s`** cached 8T read), and streamed all 3 scenes with zero temp files on disk.
* **VFS Throughput (`256 MiB` LRU, 8T):** `0.40–1.12 ms` mount latency and **`1,326.8–2,603.7 MiB/s`** cached reads across *FOUNDRY* (`36.68 MiB`), *FS25* (`156.45 MiB`), *Silesia* (`50.49 MiB`), and `rust-lld.exe` (`37.78 MiB`).

| `.nyzd` Mutated Delta Workload | Raw Input | Full `v2` `.nzo` | `.nyzd` Patch | Saved | Diff / Apply |
|---|---:|---:|---:|---:|---|
| **Unity 6 Monolith (`world_scenes.bundle`, 4 KiB mid edit)** | 960.55 MiB | 460.36 MiB | **66.3 KiB** | **99.99%** | 5.33 s / 7.52 s |
| **Unity Slice (*FOUNDRY*, DLL + JSON + `.assets` edits)** | 159.55 MiB | 36.69 MiB | **411.8 KiB** | **98.90%** | 0.37 s / 1.77 s |
| **DirectX Assets (*FS25*, `.xml` + 32 KiB `.dds` edit)** | 251.58 MiB | 122.61 MiB | **405.2 KiB** | **99.68%** | 0.96 s / 3.18 s |
| **Godot 4 Indie Build (+10 MiB asset update)** | 3,247.41 MiB | 3,178.53 MiB | **11.31 MiB** | **99.64%** | 8.69 s / 20.61 s |

---

## 3. Honest Trade-Offs

* Already-compressed media (`.mp4`, `.jpg`) compresses minimally losslessly unless you opt into FFmpeg-based *Media Shrink* (`--media-optimize`).
* At fast profiles on non-texture data, `WinRAR 7.23 -m3` achieves smaller ratios than `nyzro fast`, while `nyzro fast` packs/unpacks faster (`2.44x` pack on Silesia).
* `nyzro max` prioritizes minimum size over CPU time. `nyzro optimal` is the recommended daily default.

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]] · [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
