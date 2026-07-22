# FEBuilderGBA Wiki

Welcome to the **FEBuilderGBA** wiki — the comprehensive ROM hacking suite for the Fire Emblem GBA trilogy.

## Quick Links

- [Getting Started](Getting-Started) — How to download, install, and open your first ROM
- [Patch Database Setup](Patch-Database-Setup) — Fetch the patch database (`config/patch2`) on first run, and how to update it
- [Editors Reference](Editors) — Overview of all editor categories
- [Skill Systems (FE8)](Skill-Systems) — Add the community skills engine to unlock the Skill/Spell editors
- [Command-Line Interface](Command-Line-Interface) — CLI usage for automation and scripting
- [Decomp Project Mode](Decomp-Project-Mode) — Use a decompilation source tree as the source of truth
- [Native Android](Native-Android) — Experimental native Android (Avalonia) port
- [Native iOS](Native-iOS) — Experimental native iOS / iPadOS (Avalonia) port
- [Native Web](Native-Web) — Run in the browser via WebAssembly (**[live](https://laqieer.github.io/FEBuilderGBA/)**)
- [Release vs Nightly Build](Release-vs-Nightly-Build) — Which build to use
- [Finding More Resources Online](MoreData) — Community graphics, music, and animation resources
- [Reporting Bugs](Reporting-Bugs) — Use the in-app **Report a Bug** tool (auto-fills version/ROM + screenshot)

## Development

- [GUI Validation Methods](GUI-Validation-Methods) — MCP Computer Use vs PowerShell UI Automation comparison
- [Avalonia GUI](Avalonia-GUI) — Cross-platform Avalonia frontend details
- [Development Notes](Development-Notes) — Notes for contributors

## Supported Games

| Game | Region | ROM ID |
|------|--------|--------|
| Fire Emblem: The Binding Blade (FE6) | Japan | FE6 |
| Fire Emblem: The Blazing Blade (FE7) | Japan | FE7J |
| Fire Emblem: The Blazing Blade (FE7) | US/International | FE7U |
| Fire Emblem: The Sacred Stones (FE8) | Japan | FE8J |
| Fire Emblem: The Sacred Stones (FE8) | US/International | FE8U |

## Platforms

- **Windows** — Full-featured WinForms GUI (.NET 10.0) — **stable; bug fixes only**
- **Cross-platform desktop** — Avalonia GUI (Linux, macOS, Windows) — broad WinForms parity (~93%), still maturing — **preview; receives all new GUI features**
- **Mobile** — native **[Android](Native-Android)** (`.apk`) and **[iOS / iPadOS](Native-iOS)** (`.ipa`) builds of the Avalonia GUI — **experimental preview** (build-validated; on-device runtime maturing)
- **Web** — **[browser build via WebAssembly](Native-Web)**, live at **<https://laqieer.github.io/FEBuilderGBA/>** — **experimental preview**
- **CLI** — Command-line tools for all desktop platforms

> **GUI strategy:** the WinForms GUI is stable (bug fixes only); all new GUI
> features ship to the cross-platform Avalonia GUI. See **[GUI Strategy](GUI-Strategy)**.

## Community

- [GitHub Discussions](https://github.com/laqieer/FEBuilderGBA/discussions) — Ask questions and share projects
- [GitHub Issues](https://github.com/laqieer/FEBuilderGBA/issues) — Report **bugs** (the WinForms GUI is stable — bug fixes only)
- [Ideas Discussions](https://github.com/laqieer/FEBuilderGBA/discussions/categories/ideas) — Request **new features** (they ship to the cross-platform Avalonia GUI — see [GUI Strategy](GUI-Strategy))

## Archive

- [Archive of old wiki](https://laqieer.github.io/dw.ngmansion.xyz/)
