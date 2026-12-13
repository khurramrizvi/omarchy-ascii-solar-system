# ASCII Solar System — Omalauncher Face

A full-screen minimal, ASCII-based animated Solar System face for [Omalauncher](https://github.com/SimonSchubert/omalauncher) written in pure OWL (zero external dependencies).

<p align="center">
  <img src="previews/preview.gif" alt="ASCII Solar System Animation" width="320" />
</p>

## Features

- **Entire Solar System Overview**: Live animated heliocentric ASCII view with the glowing Sun and all 8 planets orbiting on tilted elliptical tracks.
- **Dedicated Full-Screen Planet Views**: Cycle through all 10 celestial views — **Solar System, Sun, Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune** — each with procedural 3D-shaded ASCII surface features, **rotating 3D-occulted moons** (Moon, Phobos & Deimos, Io/Europa/Ganymede/Callisto, Enceladus/Rhea/Titan, Titania/Oberon, retrograde Triton), and **3D front/back ASCII rings** (Saturn's tilted rings & Uranus's vertical rings).
- **Custom 1-to-10 Grid View & Arrangement Editor**: Switch to `GRID` mode and tap `ARRANGE` to pick anywhere from **1 up to all 10** views on a single page, toggle items on/off, use quick presets (`[ 1 ]`, `[ 4 ]`, `[ ALL ]`), and reorder them. Tap any grid card to zoom straight into its full-screen Focus View.
- **Original & Theme Synced Color Modes (persisted)**:
  - **`[ ORIGINAL ]`**: Deep night sky with authentic planetary palettes (crisp on both dark and light system themes).
  - **`[ THEME SYNCED ]`**: Adapts background, planets, rings, halo, and typography to your active Omarchy theme (works cleanly on both dark and white/light themes).
- **Zero Dependencies**: Pure OWL math, `clock`, and `android.modes` (battery-saver aware `fps`), responsive in portrait and landscape/foldable layouts.

## Previews

| Solar System | Saturn (Rings & Moons) | 4-Planet Grid | All-10 Grid (Theme Synced) |
|---|---|---|---|
| ![Solar](previews/preview-solar.png) | ![Saturn](previews/preview-saturn.png) | ![4-Grid](previews/preview-grid4.png) | ![10-Grid](previews/preview-grid10.png) |

## Install

Copy `04-solar.owl` into your Omalauncher widgets folder:

```bash
cp 04-solar.owl ~/.config/omalauncher/widgets/
owl-check 04-solar.owl
```

## License

MIT
