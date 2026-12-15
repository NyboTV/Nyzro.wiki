# Commercial Licensing & FAQ (`v0.2.4`)

Full legal terms live in [`LICENSE.md`](https://github.com/NyboTV/Nyzro/blob/main/LICENSE.md), [`LICENSE_SDK_COMMERCIAL.md`](https://github.com/NyboTV/Nyzro/blob/main/LICENSE_SDK_COMMERCIAL.md), [`nyzro-unpack/LICENSE_UNPACK.md`](https://github.com/NyboTV/Nyzro/blob/main/nyzro-unpack/LICENSE_UNPACK.md), and [`THIRD_PARTY_NOTICES.md`](https://github.com/NyboTV/Nyzro/blob/main/THIRD_PARTY_NOTICES.md).

---

## 1. Free Tiers vs. Commercial Licensing

* **Standalone `.nzo` Unpacker & Rescuer (`nyzro-unpack`, `nyzro_unpack.dll/.so/.h`):** **100% royalty-free for personal AND commercial integration** — embed `.nzo` extraction, listing, SHA-256 verification, and Reed-Solomon repair into file managers, launchers, mod managers, or OS integrations with zero fees and zero license keys *(extraction/verification/repair only; creating an encoder/packer from it is prohibited)*.
* **Personal Desktop Studio & CLI (`NyzroStudio.exe` / `nyzro`):** **100% free forever** for personal, non-commercial use — zero nag screens, zero trial popups, zero expiration, and no license key required.
* **Business / Server Desktop & CLI Use:** Companies, freelancers, and server workloads receive a **30-day free evaluation**, then a paid NYEO Business License (**`€29/seat`** or **`€199` 10-seat pack**) via [`info@nyeo.eu`](mailto:info@nyeo.eu) or [Discord](https://discord.gg/cNv8P6ecm2).
* **Game VFS, Auto-Updater & AI SDK (`nyzro_sdk`):**
  * **30-Day Free Local Evaluation & Community Free-to-Ship (`€0` under `€50,000` LTM):** Test locally out of the box with no key or registration, and even ship public indie/hobby builds free under `€50,000` trailing 12-month revenue/funding with a *"Powered by Nyzro"* credit.
  * **Commercial Shipping (`0%` Royalties, Offline Ed25519 Keys — Zero Cloud DRM):** Perpetual per-title licenses with optional **12-month Rent-to-Own** installments, zero phone-home telemetry, and optional **20%/yr** update maintenance after year 1.

### Commercial SDK Tiers (Net Prices, excl. statutory VAT)

| Tier | Fee (Net) | Rent-to-Own Option | Eligibility / Scope | What's Included |
|---|---|---|---|---|
| **Community Free** | **€0** | — | `< €50,000` LTM revenue/funding | Ship public hobby/indie builds with *"Powered by Nyzro"* credit |
| **Indie** | **€390** one-time / title | **12 × €39/mo** | Teams `< 5`, `< €250,000` revenue | All prebuilt SDK platforms, perpetual rights for 1 title (+ DLCs), 12 months SDK updates (`updates_until`). *100% credit toward upgrade on breakout hit (plus 15% self-report discount).* |
| **Small Studio** | **€1,490** one-time / title | **12 × €149/mo** | Up to `€1,000,000` revenue | All prebuilt SDK platforms, perpetual rights for 1 title (+ DLCs & patches), 12 months SDK updates, B2B email support |
| **Studio / AA** | **€4,900** one-time / title | **12 × €490/mo** | Up to `€10M` company / `€5M` title | All platforms, perpetual rights for 1 title (+ DLCs & patches), 12 months SDK updates, priority B2B support |
| **Publisher / Enterprise** | **from €15,000 / year** | Custom | Multi-title / AAA / AI / Consoles (PS5/Xbox/Switch) | Unlimited titles launched during term (shipped titles keep perpetual rights), NDA console/iOS static builds, optional SLA & source escrow |
| **Optional Update Renewal (Year 2+)** | **20% / year** | — | Optional (`€78` Indie / `€298` Small Studio / `€980` Studio) | Extends SDK update access (`updates_until` +1 year). **No kill-switch:** shipped builds keep running forever without renewing. |

*Tight pre-launch budget? Ask about our capped **`0.5%` Zero-Upfront Revenue-Share** option.*  
To request a commercial license, open a ticket in **`#licensing`** on the **[NYEO Discord](https://discord.gg/cNv8P6ecm2)** or email **[`info@nyeo.eu`](mailto:info@nyeo.eu)**.

---

## 2. Frequently Asked Questions (FAQ)

### Are there any GPL / copyleft dependencies in `nyzro_sdk` or `nyzro_unpack`?
**No.** All third-party components use permissive licenses only (`MIT`, `Apache-2.0`, `BSD-2/3-Clause`, `Zlib`, `ISC`, `Unlicense`, `0BSD`, `Unicode-3.0`). There is zero GPL/LGPL/AGPL infection.

### Why does Windows SmartScreen show "Unknown publisher"?
Nyzro is an independently bootstrapped project in public testing, and early preview installers are not yet Authenticode-signed with a paid code-signing certificate. Always download directly from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases) and verify against `SHA256SUMS.txt`.

### What happens if my 12-month SDK update period expires?
Shipped games and applications **keep running forever** without interruption. An embedded compile-time build date check means `updates_until` only prevents building against *newer* SDK releases published after your maintenance window unless you renew.

### Do I retain ownership of my `.nzo` archives?
Yes — you retain **100% ownership** of all archives and data packed with Nyzro, and anyone can extract or repair them forever using the free `nyzro-unpack` tool.

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]] · [[Benchmarks & Methodology|Benchmarks-and-Methodology]]
