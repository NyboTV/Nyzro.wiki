# Verified Benchmarks & Methodology (`v0.2.4`)

All measurements below were captured side-by-side on Windows 11 x64 (`26200`) with an **Intel Core i7-13700F** (24 logical threads), **NVIDIA GeForce RTX 4060**, `31.8 GiB` RAM, and local NVMe SSD using `nyzro.exe --no-calibration --verify full` (2x SHA-256 Verify-on-Write). Full tables & reproduce script live in [`docs/BENCHMARKS.md`](https://github.com/NyboTV/Nyzro/blob/main/docs/BENCHMARKS.md) and [`scripts/benchmark_reproduce.py`](https://github.com/NyboTV/Nyzro/blob/main/scripts/benchmark_reproduce.py).

---

## 1. Standard & Multi-Gigabyte Archive Corpora

### Game Files — *Farming Simulator 25* `.dds`/`.shapes`/`.i3d`/`.xml` (`260.81 MiB`, 173 files)

| Tool / Profile | Archive Size | Ratio | Pack Time | Unpack Speed |
|---|---:|---:|---:|---:|
| **`nyzro max`** | **149.73 MiB** | **57.41%** | 59.88 s | 127.0 MiB/s |
| **`nyzro optimal`** | **149.97 MiB** | **57.50%** | **10.86 s** | **372.1 MiB/s** |
| `7-Zip 26.01 -mx9` | 151.79 MiB | 58.20% | 34.69 s | 128.8 MiB/s |
| `7-Zip 26.01 -mx5` | 152.03 MiB | 58.29% | 13.21 s | 209.4 MiB/s |
| **`nyzro game-vfs`** | **156.45 MiB** | **59.99%** | **3.22 s** | **902.4 MiB/s** |
| **`nyzro fast` (full verify)** | **156.96 MiB** | **60.18%** | **1.59 s** | **919.1 MiB/s** |
| `WinRAR 7.23 -m5 -s` | 158.69 MiB | 60.85% | 6.96 s | 331.4 MiB/s |

### Mixed, Binary, Source & Multi-GB Real-World Workloads (`v0.2.4`)

* **Silesia (`202.12 MiB`):** `nyzro max` **42.01 MiB** (`1.16x` faster than `7-Zip -mx9` `46.43 MiB`); `nyzro optimal` **43.29 MiB** in **10.81 s** (`4.02x` faster than `7-Zip -mx9`).
* **Native Binary (`rust-lld.exe`, `208.37 MiB`):** `nyzro optimal` **32.53 MiB** in **15.61 s** (`2.27x` faster than `7-Zip -mx5` `34.89 MiB`, `240.8 MiB/s` unpack).
* **`linux-6.12.tar` (`1,474.48 MiB`):** `nyzro max` **132.87 MiB** (`4,375.6 MiB` RAM) vs `7-Zip -mx9` `134.44 MiB` (`14,982.8 MiB` RAM — `3.4x` less RAM).
* **Small-File Mod Folder (`21,032` files, `1.40 GiB`):** `nyzro optimal` **611.59 MiB** in **43.44 s** (`18.70 s` unpack) vs `7-Zip -mx5` `892.09 MiB` (`74.68 s` / `44.26 s`).
* **Ren'Py Visual Novel (`8,016` files, `9.07 GiB`):** `nyzro optimal` **4,885.82 MiB** in **30.93 s** (`15.04 s` / `263 MiB` unpack RAM) vs `WinRAR -m5 -s` `9,149 MiB` (`278 s`).
* **Free Standalone Unpacker (`nyzro-unpack.exe`):** Up to **`867.5 MiB/s`** verified unpack throughput.

---

## 2. 3-Engine 120-FPS GPU Frame-Time Jitter (`RTX 4060`, `3.24 GiB` `.nzo`)

Streaming compressed game assets in background threads (`useGpu = false` default) while actively rendering on the RTX 4060:

| Engine & Graphics API | VFS Mode | Avg Frame | **p99 Frame** | Max | Drops (`>8.33 ms` / `>16.67 ms`) | VFS Throughput |
|---|---|---:|---:|---:|---:|---:|
| **Native Vulkan (`wgpu 31`)** *(1080p PBR-ALU, 480 frames)* | Gameplay Budget (`200 MiB/s`) | `1.984 ms` | **`3.923 ms`** | `4.065 ms` | **`0` / `0`** | `73.5 MiB/s` |
| **Native Vulkan (`wgpu 31`)** | Unthrottled (`4T`) | `4.905 ms` | **`7.051 ms`** | `7.939 ms` | **`0` / `0`** | **`977.5 MiB/s`** |
| **Godot `4.8-stable` (.NET Vulkan Forward+)** *(3D 64 spheres + shadows, uncapped)* | Baseline (no VFS) | `0.220 ms` | **`0.374 ms`** | `0.426 ms` | **`0` / `0`** | — |
| **Godot `4.8-stable`** | Gameplay Budget (`200 MiB/s`) | `0.235 ms` | **`0.409 ms`** (`+0.035 ms`) | `0.686 ms` | **`0` / `0`** | `198.1 MiB/s` |
| **Godot `4.8-stable`** | Unthrottled (`4T`) | `0.280 ms` | **`0.495 ms`** (`+0.121 ms`) | `0.765 ms` | **`0` / `0`** | **`1,077.5 MiB/s`** |
| **LÖVE `11.5` (`OpenGL 3.3` + LuaJIT FFI)** *(720p GLSL + 400 quads)* | Baseline (no VFS) | `1.810 ms` | **`2.883 ms`** | `3.196 ms` | `0` / `0` | — |
| **LÖVE `11.5`** | Gameplay Budget (`200 MiB/s`) | `1.793 ms` | **`2.982 ms`** (`+0.099 ms`) | `8.59 ms` | `1` / **`0`** | `71.9 MiB/s` |
| **LÖVE `11.5`** | Unthrottled | `1.809 ms` | **`3.002 ms`** (`+0.119 ms`) | `8.44 ms` | `1` / **`0`** | `288.1 MiB/s` |

---

## 3. Standard Export vs. Nyzro `game-vfs` SDK, `.nyzd` Deltas & AI Shrinker

* **Live Unity 6 3D URP Full Game (`1,184.49 MiB`):** Drops to **`744.73 MiB` (`-37.13%`)**; `960.55 MiB` of 3D scenes compress to **`460.43 MiB` (`-52.07%`)**, mount zero-disk in **`16 ms`**, and a `4 KiB` mid-bundle edit builds a **`66.3 KiB` `.nyzd` patch (`99.99%` saved)**.
* **Multi-Size Game VFS Comparisons (`202 MiB` -> `1.40 GiB` -> `3.24 GiB` -> `9.07 GiB`):** `0.40–1.12 ms` mount latency, `0%` cached overhead with AES-256-GCM VFS, `0.75 ms` 3-layer `NyzroMountStack` setup (`4.76 µs` lookup), and `98.9–99.99%` delta bandwidth savings (`66.3 KiB`–`11.31 MiB`).
* **AI Model Shrinker (`nyzro-ml`, RTX 4060 Vulkan):**
  * `Qwen2.5-1.5B` (BF16): **`-30.08%`** VRAM, **`214.88 GB/s`** fused Vulkan GEMV, **`Cosine = 1.000000`**
  * `Stable Diffusion VAE`: **`-65.45%`** lossless size/VRAM reduction
  * `Whisper-Small`: **`-64.28%`** lossless size/VRAM reduction

---

## 4. Honest Trade-Offs

* Already-compressed media (`.mp4`, `.jpg`) and 4-bit quantized LLMs (`Q4_K_M`) compress minimally losslessly unless you opt into FFmpeg-based *Media Shrink* (`--media-optimize`).
* `nyzro max` prioritizes minimum size over CPU time; `nyzro optimal` is the recommended daily default.

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]] · [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
