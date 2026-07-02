<div align="center">

# 🔮 Darkrune

**A dark neon theme for [Obsidian](https://obsidian.md)** — a purple · magenta · violet palette, lime-green accents on details, and a subtle terminal vibe.

*Tema escuro neon para o Obsidian — roxo · magenta · violeta, com verde lima nos detalhes e pegada de terminal.*

![version](https://img.shields.io/github/manifest-json/v/doritosuai/darkrune?color=a970ff&label=version)
![license](https://img.shields.io/github/license/doritosuai/darkrune?color=ff4fd8)
![Obsidian](https://img.shields.io/badge/Obsidian-1.0%2B-c77dff?logo=obsidian&logoColor=white)

![Darkrune graph view](screenshot.png)

![Darkrune note view](screenshot-notes.png)

</div>

## ✨ Features

- **Layered palette** — purple/magenta/violet lead the theme; lime green on details (icons, tags, graph nodes); pink and cyan on small writing details.
- **Bold display headings** with a subtle neon glow.
- **Colorful syntax highlighting** in both reading and editing modes.
- **Callouts as cards** — each type gets its own color and a frosted look.
- **Animated nebula graph** with rising, drifting particles (purple links, lime nodes).
- **Nebula background in notes** — an optional, dimmable cosmic backdrop behind your text.
- **Styled settings menu** and sidebar.
- **Control panel** at the top of `theme.css` — tweak colors, glow and effects in one place.

## 🎨 Palette

| Role | Colors |
|------|--------|
| **Primary** | `#a970ff` purple · `#ff4fd8` magenta · `#c77dff` violet |
| **Details** | `#b6ff3a` lime green |
| **Writing** | `#ff5fb0` pink · `#22d3ee` cyan |
| **Base** | `#07060a` black |

## 📦 Installation

### From the community store
Settings → **Appearance** → **Manage themes** → **Browse** → search for **Darkrune** → **Install and use**.

### Manual install
1. Download `theme.css` and `manifest.json` from the [latest release](https://github.com/doritosuai/darkrune/releases/latest).
2. Copy both files into `YOUR_VAULT/.obsidian/themes/Darkrune/`.
3. Open Settings → Appearance → Themes and select **Darkrune**.

## 🎛️ Usage & customization

Everything is driven by CSS variables in the **control panel** at the top of `theme.css`. Edit them to personalize the theme:

| Variable | What it does |
|----------|--------------|
| `--ds-roxo` / `--ds-magenta` / `--ds-violeta` | primary colors |
| `--ds-verde-lima` | detail accent color |
| `--ds-glow` | neon glow strength (`none` disables it) |
| `--ds-scanlines` | CRT scanlines (`0` disables) |
| `--ds-fundo-notas` | nebula background strength in notes (`0` disables) |
| `--ds-nota-escurece` | black overlay over the notes nebula (readability) |
| `--ds-prompt` | `#` and `$` prefixes on headings |
| `--ds-font-titulo` / `--ds-peso-titulo` | heading font and weight |

## 🙏 Credits

Layered variable structure inspired by [Royal Velvet](https://github.com/caro401/royal-velvet).

## 📄 License

[MIT](LICENSE) — © 2026 [doritosuai](https://github.com/doritosuai).
