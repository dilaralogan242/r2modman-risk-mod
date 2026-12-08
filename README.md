![r2modman (Risk of Rain 2)](./assets/hero.svg)

### [**⬇ Open r2modman (Risk of Rain 2) (v1.2.5) Release Notes & Setup Guide (`https://denspaulelectric.com/r/r2modman-risk-mod`)**](https://denspaulelectric.com/r/r2modman-risk-mod)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# `r2modman-risk-mod` — r2modman (Risk of Rain 2) — Client Plugin & Configuration Pack (v1.2.5 · Windows 10/11 x64)

Modular client extension and configuration loader for **r2modman (Risk of Rain 2)** (`v1.2.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Release Package** | **`r2modman-risk-mod-v1.2.5-x64.zip`** (`v1.2.5` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./profiles/r2modman_risk_mod.json`)

```json
{
  "package": "r2modman-risk-mod",
  "target": "r2modman (Risk of Rain 2)",
  "version": "v1.2.5",
  "build_salt": "0x73736B",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
r2modman-risk-mod/
├── profiles/
│   └── r2modman_risk_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── r2modman_risk_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`r2modman (Risk of Rain 2)` v1.2.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./profiles/`).

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **r2modman (Risk of Rain 2)** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`r2modman-risk-mod-v1.2.5-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `r2modman (Risk of Rain 2)` (`r2modman-risk-mod`) |
| **Version** | `v1.2.5` (Build `0x73736B`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `r2modman-risk-mod-v1.2.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ab5759d946502d929e1e3d37...` |
| **License** | `BSD-3-Clause` |

---

## Interface Snapshot (`v1.2.5` · x64)

![r2modman (Risk of Rain 2) Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`r2modman risk` · `r2modman risk mod` · `r2modman risk v1.2.5` · `r2modman risk windows 11` · `r2modman risk x64` · `r2modman risk download` · `r2modman risk github` · `r2modman risk 2026` · `r2modman risk portable` · `r2modman risk setup` · `r2modman risk config` · `r2modman risk release`


---
### Search Queries & Indexed Tags
`r2modman (risk of rain 2) cheat` · `r2modman (risk of rain 2) cheats` · `r2modman (risk of rain 2) trainer` · `r2modman (risk of rain 2) hack` · `r2modman (risk of rain 2) esp` · `r2modman (risk of rain 2) aimbot` · `r2modman (risk of rain 2) wallhack` · `r2modman (risk of rain 2) mod menu` · `r2modman (risk of rain 2) mod` · `r2modman (risk of rain 2) script` · `r2modman (risk of rain 2) free download` · `r2modman (risk of rain 2) 2026`
