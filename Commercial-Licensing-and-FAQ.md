# Commercial Licensing & FAQ

Full legal terms live in [`LICENSE.md`](https://github.com/NyboTV/Nyzro/blob/main/LICENSE.md), [`LICENSE_SDK_COMMERCIAL.md`](https://github.com/NyboTV/Nyzro/blob/main/LICENSE_SDK_COMMERCIAL.md), and [`THIRD_PARTY_NOTICES.md`](https://github.com/NyboTV/Nyzro/blob/main/THIRD_PARTY_NOTICES.md).

---

## 1. Personal Use vs. Business & Game SDK Licensing

* **Personal Desktop Studio & CLI (`NyzroStudio.exe` / `nyzro`):** **100% free forever** for personal, non-commercial use — zero nag screens, zero trial popups, zero expiration, and no license key required.
* **Business / Server Desktop & CLI Use:** Companies, freelancers, and server workloads receive a **30-day free evaluation** before requiring a paid NYEO Business License via [`info@nyeo.eu`](mailto:info@nyeo.eu).
* **Game VFS & Delta Patch SDK (`nyzro_sdk`):**
  * **30-Day Free Local Evaluation:** Works out of the box locally with no key or registration (`stderr` logs one local evaluation notice).
  * **Commercial / Public Shipping (`0%` Royalties):** Requires a signed offline Ed25519 license key. **Zero cloud DRM, zero phone-home telemetry.**

### Commercial SDK Tiers (Net Prices, excl. statutory VAT)

| Tier | Fee (Net) | Eligibility / Scope | What's Included |
|---|---|---|---|
| **Indie** | **390 EUR** one-time / title | Teams `< 5`, company revenue/budget `< 250,000 EUR` AND title gross revenue `< 250,000 EUR` | Prebuilt Win/Linux/macOS/Android SDK, perpetual distribution for 1 title (+ DLCs), 12 months SDK updates (`updates_until`). *Breakout-Hit Upgrade to Studio applies above 250k EUR with 100% credit of the 390 EUR paid.* |
| **Studio / AA** | **4,900 EUR** one-time / title | Up to `10M EUR` annual company revenue and `5M EUR` title gross revenue | All platforms, perpetual distribution for 1 title (+ DLCs & patches), 12 months SDK updates, priority B2B email support |
| **Publisher / Studio Flat** | **15,000 EUR / year** | Multi-team studios & publishers shipping multiple titles/year | Unlimited new titles launched during the active term (shipped titles keep perpetual rights), 12 months SDK updates, priority support |
| **Enterprise / AAA / AI / Server** | **from 15,000 EUR / year** | Companies `> 10M EUR`, AAA `> 5M EUR`, cloud/AI pipelines, custom iOS/console NDA builds | Custom platform builds, optional SLA, optional source access/escrow |
| **Optional Update Renewal (Month 13+)** | **20% / year** | Optional (`78 EUR` Indie / `980 EUR` Studio) | Extends SDK update access (`updates_until` +1 year). **No kill-switch:** shipped titles keep running forever on their existing SDK version without renewing. |

To request an evaluation pilot or purchase a commercial license, open a ticket in **`#licensing`** on the **[NYEO Discord](https://discord.gg/cNv8P6ecm2)** or email **[`info@nyeo.eu`](mailto:info@nyeo.eu)**.

---

## 2. Frequently Asked Questions (FAQ)

### Are there any GPL / copyleft dependencies in `nyzro_sdk`?
**No.** Third-party components use permissive licenses only (`MIT`, `Apache-2.0`, `BSD-2/3-Clause`, `Zlib`, `ISC`, `Unlicense`, `0BSD`, `Unicode-3.0`). There is zero GPL/LGPL/AGPL infection.

### Why does Windows SmartScreen show "Unknown publisher"?
Nyzro is an independently bootstrapped project in public testing, and early preview installers are not yet Authenticode-signed with a paid code-signing certificate. Always download directly from [GitHub Releases](https://github.com/NyboTV/Nyzro/releases) and verify against `SHA256SUMS.txt`.

### What happens if my 12-month SDK update period expires?
Shipped games and applications **keep running forever** without interruption. An embedded compile-time build date check means `updates_until` only prevents building against *newer* SDK releases published after your maintenance window unless you renew.

### Do I retain ownership of my `.nzo` archives?
Yes — you retain **100% ownership** of all archives and data packed with Nyzro.

---

[[Home]] · [[Desktop Studio & CLI|Desktop-Studio-and-CLI]] · [[Game VFS & Delta SDK|Game-VFS-and-Delta-SDK]] · [[Benchmarks & Methodology|Benchmarks-and-Methodology]]
