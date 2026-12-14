# Zero-Disk Game VFS & Serverless `.nyzd` Delta SDK (`nyzro_sdk`)

Nyzro enables games and applications to mount compressed `.nzo` asset bundles directly into RAM in **< 1 ms** without extracting temporary files, and distribute compact **`.nyzd` binary delta patches** on any static file host without running a patch server.

---

## 1. Engine & Language Bindings Included in `Nyzro-SDK`

Download `Nyzro-SDK-v0.2.0.zip` (or `.nzo`) from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases/latest):

* **Prebuilt Native Binaries:**
  * `Windows x64`: `nyzro_sdk.dll` & `nyzro_sdk.lib` (GPU + CPU, hardware-verified)
  * `Linux x64`: `libnyzro_sdk.so` (CPU-only CI build)
  * `macOS ARM64`: `libnyzro_sdk.dylib` (Apple Silicon CPU-only CI build, unsigned)
  * `Android ARM64 / ARMv7`: `libnyzro_sdk.so` (`cargo-ndk` CI builds + native `Java_eu_nyeo_nyzro_NyzroSdk_*` JNI)
* **Turnkey Integrations:**
  * **Unity (UPM `com.nyeo.nyzro.vfs`):** Pre-bundled cross-platform `Plugins/`, IL2CPP-safe callbacks, `NyzroVfsManager`, `AssetBundle.LoadFromStreamAsync`, `NyzroAutoUpdater`, plus **Tools -> Nyzro -> Game VFS Packer & Delta Builder**.
  * **Godot 4:** `NyzroGodotVfs.cs` (.NET node) + `NyzroUpdaterUi.gd` + C++ GDExtension source bridge.
  * **Unreal Engine 5:** `NyzroVfs.uplugin` + `FNyzroArchiveMount` + Blueprint `UNyzroUpdaterSubsystem`.
  * **Ren'Py:** Drop-in `nyzro_renpy.rpy` loader hook + `screen nyzro_updater`.
  * **GameMaker & LuaJIT / LÖVE2D:** `nyzro_gml.gml` bridge & zero-compile `nyzro_ffi.lua`.
  * **Node.js / TypeScript / Electron / RPG Maker MZ:** `npm install @nyeo/nyzro-sdk` (`koffi` FFI + `index.d.ts` + `NyzroRpgMakerPlugin.js`).
  * **C / C++17 / CMake / C# / Python / Go / Safe Rust:** Panic-safe `73`-export C-ABI (`nyzro_sdk.h`) with `NyzroMountStack` overlay priority stacks, `nyzro_compress_buffer` / `decompress_buffer`, VFS background prefetching, live pause/cancel (`NyzroJobControl`), and optional `app_id` license binding.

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
const mount = sdk.mount("game_assets.nzo", 128);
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

The SDK Auto-Updater supports **Online Signed Manifests** (Ed25519 + Dijkstra shortest delta hop + HTTP `Range` resume via WinHTTP on Windows / `curl` on Linux & macOS), **Bring-Your-Own Downloader** (`nyzro_updater_check_json` + `nyzro_updater_apply_local_patch` — recommended on Android & itch.io/MEGA), and **Offline Drop-In `.nyzd` Patching**.

---

## 4. Runtime Gameplay Protection & Presets

* **3-Tier `GameVfs` Presets:** `game-vfs-fast` (`Zstd L3` dev iteration), `game-vfs-balanced` (`Zstd L9`), and default `game-vfs` (`Zstd L19` for shipping builds — ~1+ GB/s cached VFS reads, never slow `LZMA2`/`PPMd` decoders).
* **GPU Safety:** VFS mounts default to `useGpu = false` so the running game keeps 100% GPU headroom.
* **Gameplay Budget Cap:** Call `set_gameplay_safe_budget()` (`2` workers, `200 MiB/s`, `allowGpu = false`) during active gameplay or `set_unlimited_budget()` on loading screens.

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Benchmarks & Methodology|Benchmarks-and-Methodology]] · [[Commercial Licensing & FAQ|Commercial-Licensing-and-FAQ]]
