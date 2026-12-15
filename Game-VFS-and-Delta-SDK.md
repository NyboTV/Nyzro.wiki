# Zero-Disk Game VFS, AI Runtime & Serverless `.nyzd` Delta SDK (`v0.2.4`)

Nyzro enables games and applications to mount compressed `.nzo` asset bundles directly into RAM in **< 1 ms** without extracting temporary files, stream background assets at **`1+ GiB/s` with zero 120-FPS frame drops**, shrink local BF16/FP16 AI models by **30–65% VRAM**, and distribute compact **`.nyzd` binary delta patches** on any static file host without running a patch server.

---

## 1. Engine & Language Support Matrix (10 Live-Verified Targets)

Download `Nyzro-SDK-v0.2.4.zip` (`54.45 MiB`) or `Nyzro-SDK-v0.2.4.nzo` (`17.98 MiB`, `-66.99%`) from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases/latest) — or install via `npm install @nyeo/nyzro-sdk`:

| SDK / Engine Target | Status (`v0.2.4`) | Highlights |
|---|---|---|
| **Unity 6 (`UPM com.nyeo.nyzro.vfs`)** | **Live Hardware-Verified** | `1.18 GiB -> 744.73 MiB` (`-37.13%`), `16 ms` zero-disk mount, `66.3 KiB` `.nyzd` patch, Editor Packer & Delta UI |
| **Godot 4 (`4.8-stable` .NET + GDExtension)** | **Live Hardware-Verified** | `NyzroGodotVfs.cs`, `NyzroUpdaterUi.gd`, C++ GDExtension, `1,077.5 MiB/s` VFS with `0` dropped 120-FPS frames (`+0.035–0.121 ms` p99) |
| **Ren'Py (`8.3.7`)** | **Live Hardware-Verified** | Drop-in `nyzro_renpy.rpy` loader hook + `screen nyzro_updater`; `9.07 GiB` build shrunk `-46.1%` |
| **LÖVE2D (`11.5` LuaJIT FFI)** | **Live Hardware-Verified** | Zero-compile `nyzro_ffi.lua`, `288 MiB/s` OpenGL background stream with `0` dropped 60-FPS frames |
| **C / C++17 / CMake (Custom Engines)** | **Live Hardware-Verified** | `73`-export panic-safe C-ABI (`nyzro_sdk.h`), `NyzroMountStack`, Standalone `GameUpdater.exe` template |
| **C# / .NET (`8` / `10`)** | **Live Hardware-Verified** | `NyzroSdk.cs` P/Invoke wrapper, `Stream` adapter, `NyzroMountStack`, `set_budget_ex` |
| **Python (`3.12+`)** | **Live Hardware-Verified** | `nyzro_sdk.py` + `nyzro_ml.py` (`VRAM` model streaming & fused Vulkan GEMV) |
| **Node.js / TypeScript / Electron / RPG Maker MZ** | **Live Hardware-Verified** | `npm install @nyeo/nyzro-sdk` (`koffi` FFI, `index.d.ts`, `NyzroRpgMakerPlugin.js`, auto native download + SHA-256) |
| **Safe Rust & Go (`cgo`)** | **Live Hardware-Verified** | Safe RAII Rust crate (`nyzro-ffi/rust`) & Go `cgo` binding (`nyzro-ffi/go`) |
| **GameMaker (`nyzro_gm_bridge.c` + GML)** | **C-Bridge DLL Compiled & Verified** | Native `nyzro_gm_bridge.dll` + `nyzro_gml.gml` ready for GameMaker IDE |
| **Unreal Engine 5 (`NyzroVfs.uplugin`)** | **Source-Complete (Community Test Welcome)** | `FNyzroArchiveMount` + Blueprint `UNyzroUpdaterSubsystem` |
| **Android JNI (`ARM64` / `ARMv7`)** | **CI-Built `.so` (Device Test Welcome)** | `libnyzro_sdk.so` + `NyzroSdk.kt` / `NyzroSdk.java` |

* **Prebuilt Native Libraries Included:** Windows x64 (`nyzro_sdk.dll` GPU+CPU), Linux x64 (`libnyzro_sdk.so`), macOS ARM64 (`libnyzro_sdk.dylib`), Android ARM64 & ARMv7 (`libnyzro_sdk.so`).

---

## 2. Quick Integration Examples

### Unity C# (`AssetBundle.LoadFromStreamAsync`)

```csharp
using var mount = NyzroArchiveMount.Mount("Builds/ContentPack.nzo", cacheMb: 256);
NyzroEntryStream stream;
var req = NyzroAssetBundleLoader.LoadBundleAsync(mount, "bundles/level_01.bundle", out stream);
// Keep stream and mount alive while req and loaded assets are active, then Dispose() on unload.
```

### Node.js / Electron

```js
import { NyzroSDK } from "@nyeo/nyzro-sdk";

const sdk = new NyzroSDK();
const mount = sdk.mount("game_assets.nzo", { cacheMb: 128 });
const bytes = mount.read("configs/items.json");
mount.close();
```

### Python (`nyzro_sdk.py`)

```python
from nyzro_sdk import NyzroSDK

sdk = NyzroSDK()
sdk.pack_ex(["./assets"], "game_assets.nzo", profile="game_vfs", use_gpu=False)
with sdk.mount("game_assets.nzo", cache_mb=128) as m:
    data = m.open_stream("levels/config.json").read()
```

---

## 3. Serverless `.nyzd` Delta Patching & 3-Mode Auto-Updater

1. **Developer builds delta:** `nyzro diff .\Build_v1.nzo .\Build_v2.nzo -o .\Update_v1_to_v2.nyzd`
2. **Host anywhere static:** Upload full `Build_v2.nzo` + small `.nyzd` patch on GitHub Releases, itch.io, MEGA, Patreon, Cloudflare R2, or S3.
3. **Player applies locally:** Reads unchanged `98%+` of chunks directly from `Build_v1.nzo` on disk, combines with `.nyzd`, verifies SHA-256, and swaps atomically.

The SDK Auto-Updater supports **Online Signed Manifests** (Ed25519 + Dijkstra shortest delta hop + HTTP `Range` resume via WinHTTP on Windows / `curl` on Linux & macOS), **Bring-Your-Own Downloader** (`nyzro_updater_check_json` + `nyzro_updater_apply_local_patch` — recommended on Android & itch.io/MEGA), and **Offline Drop-In `.nyzd` Patching**. → Full guide: [`docs/DELTA_PATCHING.md`](https://github.com/NyboTV/Nyzro/blob/main/docs/DELTA_PATCHING.md)

---

## 4. Runtime Gameplay Protection & Zero-Jitter Streaming

* **3-Tier `GameVfs` Presets:** `game-vfs-fast` (`Zstd L3` dev iteration), `game-vfs-balanced` (`Zstd L9`), and default `game-vfs` (`Zstd L19` for shipping builds — `~1+ GiB/s` cached VFS reads, never slow `LZMA2`/`PPMd` decoders).
* **GPU Safety:** VFS mounts default to `useGpu = false` so the running game keeps 100% GPU headroom (`0` dropped 120-FPS frames even while streaming `1,077.5 MiB/s` on RTX 4060).
* **Gameplay Budget Cap:** Call `set_gameplay_safe_budget()` (`2` workers, `200 MiB/s`, `allowGpu = false` -> `198.1 MiB/s` measured) during active gameplay or `set_unlimited_budget()` on loading screens.
* **AI Model Runtime (`nyzro-ml`):** Lossless GPU VRAM compression for `.safetensors` / `.gguf` / `.onnx` (`Qwen2.5-1.5B` `-30.08%`, `SD-VAE` `-65.45%`, `Whisper-Small` `-64.28%`, `Cosine = 1.000000`, `214.88 GB/s` fused Vulkan GEMV).

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Benchmarks & Methodology|Benchmarks-and-Methodology]] · [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
