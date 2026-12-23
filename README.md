# Omarchy NIN Theme

Dark OLED black and lavender/purple theme for **Omarchy 4**, inspired by a real Nine Inch Nails
live concert LED backdrop — featuring a custom abandoned-studio wallpaper (environment inspired by
a photograph from [UrbexLens](https://www.urbexlens.com/)), matching dark purple window bars
(`#1b1829`), matching Chrome toolbar tint (`#29243d`), and a high-contrast light purple terminal selection highlight (`#b997e3` background
with `#000000` text).

![NIN Theme — Desktop](preview.jpg)

![NIN Theme — btop & Files](screenshot-apps.jpg)

![NIN Theme — Wallpaper](screenshot-desktop.jpg)

## Install

```sh
omarchy theme install https://github.com/anderskavcic/omarchy-nin-theme.git
```

## Palette Highlights

| Role | Hex |
|---|---|
| Background | `#000000` |
| Window bar / Surface | `#1b1829` |
| Chrome theme (`chromium.theme`) | `#29243d` |
| Foreground | `#CFB4DF` |
| Accent | `#7c73b2` |
| Selection background | `#b997e3` |
| Selection foreground | `#000000` |
| Magenta / Bright magenta | `#b997e3` / `#d3a7ff` |

Validated with `omarchy agent look theme` (`problems: none`).

## Contents

- [`colors.toml`](colors.toml) — complete Omarchy 4 palette (generates all app themes cleanly)
- [`chromium.theme`](chromium.theme) — dark purple Chromium/Chrome theme color (`41,36,61` / `#29243d`)
- [`backgrounds/7-nin-studio-final.jpg`](backgrounds/7-nin-studio-final.jpg) — custom abandoned-studio NIИ wallpaper (`1920x1080`)
- [`preview.jpg`](preview.jpg) — primary theme preview screenshot (desktop + floating `btop`)
- [`screenshot-apps.jpg`](screenshot-apps.jpg) — `btop` and Files screenshot
- [`screenshot-desktop.jpg`](screenshot-desktop.jpg) — empty desktop wallpaper screenshot
