# Changelog

All notable player-facing changes to LumaSight are documented in this file.

## [1.0.0] - 2026-12-23

Initial public release of LumaSight for Minecraft 26.3 (Fabric, Java 25).

### Added
- Dual-engine lighting with Gamma, Night Vision, and Hybrid Auto (automatic flicker-free virtual Night Vision when Iris Shaders are active)
- Smart Auto-Cave and underwater sensor with configurable sky and block light thresholds and exit fade delay
- Three-tab settings screen (General, Auto-Cave, Display) with live unblurred world preview, Shift-snap sliders, top-right close button, and two-click reset confirmation
- On-screen HUD indicator pill with adjustable corner position, background opacity, optional sky and block light readout, and automatic F1/F3 hiding
- Animated gradient actionbar feedback and optional sound cues
- Built-in presets (night, cave, balanced, full, max) and up to 16 custom presets via `/lumasight preset`
- Temporary timed boosts via `/lumasight temp <percent> <seconds>` and `/lumasight temp cancel`
- Optional Hold-to-Peek keybind (unbound by default in Controls)
- Selectable fade transition curves (Linear, Ease Out, Ease In-Out)
- Optional per-dimension brightness scaling for Overworld, Nether, and End
- Fair-play pause during Blindness and Darkness, plus optional Freezing pause
- Optional local per-world and per-server profiles stored using hashed identifiers
- Diagnostics and local session counter commands (`/lumasight status`, `/lumasight stats`, `/lumasight debug`)
- Mod Menu integration and Options/Video Settings quick toggle button
- Compatible with BadOptimizations lightmap caching
- Safe config backups, automatic migration, and validation on reload
- English, Spanish, German, and French translations for keybinds and Mod Menu metadata
- 512x512 pixel-art eye icon

### Notes
- Does not overwrite Minecraft's saved gamma option in `options.txt`.
- Verified in-game on Minecraft 26.3 (Fabric Loader 0.18.0+, Fabric API, Java 25).
- No telemetry, no analytics, and no external library dependencies beyond Fabric API.
