<div align="center">
  <img src="docs/assets/icon.png" width="128" height="128" alt="LumaSight Logo" />
  <h1>LumaSight</h1>
  <p>Lightweight client-side brightness mod for Fabric (Minecraft 26.3).</p>
  <p>
    <a href="https://rayastra.github.io/LumaSight/">Documentation</a> ·
    <a href="https://github.com/RayAstra/LumaSight/releases">Releases</a> ·
    <a href="https://github.com/RayAstra/LumaSight/issues">Issues</a> ·
    <a href="https://github.com/RayAstra/LumaSight/discussions">Discussions</a> ·
    <a href="https://www.rayverse.online">RayVerse</a>
  </p>
</div>

---

## Features

- **Dual-Engine Lighting**: Switch between `Gamma`, `Night Vision`, and `Hybrid Auto` (automatically uses flicker-free virtual Night Vision when Iris Shaders are active).
- **Smart Auto-Cave & Underwater Sensor**: Automatically turns brightness on inside dark caves, underwater, the Nether, and the End with configurable thresholds and exit delay.
- **Presets & Timed Boosts**: Built-in presets (`night`, `cave`, `balanced`, `full`, `max`), up to 16 saved presets, and temporary boosts (`/lumasight temp <percent> <seconds>`).
- **Three-Tab Settings Menu**: Clean `General`, `Auto-Cave`, and `Display` tabs with live unblurred world preview, Shift-snap sliders, and two-click reset confirmation.
- **Smooth Transitions**: Choose `Linear`, `Ease Out`, or `Ease In-Out` fade curves with adjustable duration (0–2000 ms).
- **Fair-Play Effect Pause**: Pauses brightness boost during Blindness and Darkness (plus optional Freezing pause).
- **On-Screen HUD Pill & Actionbar**: Adjustable corner position, background opacity, optional `S:x B:y` light readout, and animated actionbar feedback. Auto-hides with `F1` and `F3`.
- **Optional Local Profiles**: Remember separate settings per world or server locally using hashed identifiers (never stores plaintext server addresses).
- **Privacy First**: No telemetry, no analytics, no auto-downloaders, no network requests.
- **Multi-Language**: English, Spanish, German, and French translations for keybinds and Mod Menu metadata.

## Supported Versions

| Minecraft | Loader | Java | Required | Status |
| :--- | :--- | :---: | :--- | :--- |
| `26.3` | Fabric (`>=0.18.0`) | `25+` | Fabric API (`0.170.0+26.3`) | Verified |
| `26.1` – `26.1.2` | Fabric (`>=0.18.0`) | `25+` | Fabric API (`0.155.5+26.1.2`) | Pending final in-game check |

Optional: **Mod Menu**, **Iris Shaders**.

## Installation

1. Install **Fabric Loader** (`0.18.0+`) with Java `25+`.
2. Download **Fabric API** matching your Minecraft version.
3. Place the LumaSight JAR and Fabric API into your client `mods/` folder.
4. *(Optional)* Add **Mod Menu** and **Iris Shaders**.

## Default Keybindings

| Key | Action |
| :--- | :--- |
| `G` | Toggle brightness ON / OFF (hold + scroll to step brightness) |
| `H` | Open LumaSight Settings |
| `V` | Toggle Auto-Cave Sensor |
| Unbound | Hold to Peek Brightness |

## Commands (aliases: `/ls`, `/bright`)

| Command | Description |
| :--- | :--- |
| `/lumasight` | Open the settings screen |
| `/lumasight toggle \| on \| off` | Toggle or set manual brightness |
| `/lumasight set <0-1500>` | Set target brightness percentage |
| `/lumasight mode <gamma\|nv\|auto>` | Switch lighting engine |
| `/lumasight cave [on\|off\|toggle]` | Configure the Auto-Cave sensor |
| `/lumasight preset <list\|load\|save\|delete> [name] [%]` | Manage named presets |
| `/lumasight temp <0-1500> <1-3600> \| cancel` | Start or cancel a temporary boost |
| `/lumasight status` | View current state, light levels, mode, and shader status |
| `/lumasight stats` | View local session counters |
| `/lumasight debug [on\|off]` | Toggle debug logging |
| `/lumasight reload` | Safely reload `config.yml` and `messages.yml` |
| `/lumasight about` | View version and links |

## Configuration

Settings are saved locally in `config/lumasight/config.yml` and `config/lumasight/messages.yml`.
- Safe atomic saves prevent half-written configs.
- Old configs migrate automatically with a backup saved first.
- Optional settings like dimension scaling (`auto-cave-sensor.use-dimension-percent`), light readout (`ui.hud-show-light-level`), freezing pause (`general.respect-freezing`), and world profiles (`profiles.enabled`) are off by default.

## Support & Bug Reports

Please open an [Issue](https://github.com/RayAstra/LumaSight/issues) with your Minecraft version, Fabric Loader version, installed rendering mods (Sodium/Iris/BadOptimizations), and any error reference code (for example `ERR-4F2A`).

## License

**All Rights Reserved** — Copyright (c) 2026 Ray (`RayAstra`). See [LICENSE](LICENSE).
