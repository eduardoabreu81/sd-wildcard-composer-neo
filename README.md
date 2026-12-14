# 🎴 Wildcard Composer

<div align="center">

[![Forge Neo](https://img.shields.io/badge/Forge-Neo-blue)](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo)
[![reForge](https://img.shields.io/badge/reForge-Gradio_6-blue)](https://github.com/Panchovix/stable-diffusion-webui-reForge)
[![Gradio](https://img.shields.io/badge/Gradio-4.40_%7C_6-orange)](https://gradio.app/)
[![Version](https://img.shields.io/badge/Version-0.1.1-brightgreen)](https://github.com/eduardoabreu81/sd-wildcard-composer-neo)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Extension for [Stable Diffusion WebUI Forge - Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) and [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)**

</div>

A **Category → Item** picker for inserting `__wildcard__` tokens into the prompt, instead of hunting through folders or typing them by hand. Renders inline under Generation in txt2img/img2img as a collapsed accordion.

> [!Important]
> Requires [sd-dynamic-prompts](https://github.com/adieyal/sd-dynamic-prompts) to actually resolve the inserted tokens at generation time — this extension only writes the token into the prompt.

---

## 📋 Table of Contents

- [What's New](#-whats-new)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [How it Works](#-how-it-works)
- [Installation](#-installation)
- [Settings](#-settings)
- [Credits](#-credits)

---

## 🆕 What's New

### v0.1.1 - Runs On reForge

- **Runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)** - the Category list now starts empty on reForge (Gradio 6), so picking a category fills the Item list; before, the first category came preselected with no items to pick. Forge Neo is unchanged

### v0.1.0 - First Release

A Category → Item picker for inserting `__wildcard__` tokens into the prompt in Forge Neo or reForge, instead of hunting through folders or typing them by hand. Requires [sd-dynamic-prompts](https://github.com/adieyal/sd-dynamic-prompts) to resolve the tokens at generation time.

- **Cascading picker**: one Category dropdown feeding an Item dropdown
- **Auto-categorization** of every scanned wildcard, with whole composed-scene wildcards detected structurally
- **Manual override**: a Categorize panel to fix a wrong guess, which always wins over the heuristic
- **Live rescan** of the wildcards folder without reloading the UI
- **Fully decoupled**: insertion is client-side, so it cannot affect sd-dynamic-prompts or other prompt extensions

Full version history: [Changelog](https://github.com/eduardoabreu81/sd-wildcard-composer-neo/wiki/Changelog) on the wiki.

---

## 🖼️ Screenshots

<div align="center">

| Picker | Categorize panel |
|---|---|
| ![Category and Item picker, collapsed](.github/screenshots/picker.png) | ![Categorize panel for fixing a wrong guess](.github/screenshots/categorize-panel.png) |
| The accordion collapsed to its default state, with 1195 wildcards found and the Category/Item dropdowns empty and ready to pick. | The "Categorize" sub-panel expanded, with the "Uncategorized only" checkbox and the Wildcard/Category dropdowns used to fix a wrong auto-guess by hand. |

![Category dropdown open, showing entry counts per category](.github/screenshots/category-dropdown.png)

The Category dropdown open mid-generation, listing all 23 categories with their live entry counts (e.g. `PRESET (457)`, `OUTFIT (192)`, `POSE (120)`) — picking one filters the Item dropdown down to just that category's wildcards.

</div>

---

## 🎯 Features

- **Cascading picker** — one Category dropdown feeding an Item dropdown, instead of a fixed row per category. With ~23 categories and some running into the hundreds of entries, that keeps the UI compact.
- **Auto-categorization** — every scanned wildcard is bucketed by a keyword heuristic (`data/category_rules.json`); whole composed-scene wildcards (heavy nesting, dense multi-clause lines) are detected structurally and filed under `PRESET` instead of guessed by keyword.
- **Manual override** — a "Categorize" panel to fix a wrong guess by hand, saved to `data/category_overrides.json` and always wins over the heuristic.
- **Live rescan** — 🔄 re-scans the wildcards folder without reloading the UI.
- **Fully decoupled** — no `process()` hook, never reads `p.all_prompts`. Insertion is 100% client-side; it can't affect sd-dynamic-prompts or other prompt extensions even if they're disabled or removed.

---

## ⚙️ How it Works

1. **Scan** — on load (and on refresh), it scans your wildcards folder for `.txt` and `.yaml`/`.yml` files — the same folder [sd-dynamic-prompts](https://github.com/adieyal/sd-dynamic-prompts) uses (`shared.opts.wildcard_dir`, or the first `extensions/*/wildcards` found). Everything else (`.json`, `.card`, `.safetensors`, images, ...) is ignored on purpose.
2. **Categorize** — each wildcard is filed into a category by keyword match against `data/category_rules.json` (first match wins). A `.txt` wildcard whose lines nest wildcards from more than one distinct family, or whose lines average past a comma-density threshold, is classified as a `PRESET` (a whole scene) rather than an atomic ingredient.
3. **Pick & insert** — choose a Category, then an Item, then click ➕. `javascript/wildcard_composer.js` writes the raw `__wildcard__` token straight into the native prompt textarea. Resolution at generation time is handled entirely by sd-dynamic-prompts, exactly as it already does for hand-typed wildcards.

---

## 📦 Installation

1. Open Forge Neo or reForge
2. Go to **Extensions** → **Install from URL**
3. Paste: `https://github.com/eduardoabreu81/sd-wildcard-composer-neo`
4. Click **Install** and reload the WebUI

Requires [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) (Gradio 4.40) or [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), Python 3.10+, and `pyyaml` (installed automatically by `install.py` if missing).

---

## 🔧 Settings

`Settings → Wildcard Composer` exposes the full category taxonomy (comma-separated). Only categories that currently have at least one wildcard get a slot in the picker; adding a brand-new category name there requires reloading the UI afterward.

---

## 📄 Credits

- **[sd-dynamic-prompts](https://github.com/adieyal/sd-dynamic-prompts)** by adieyal — resolves the `__wildcard__` tokens this extension inserts
- **[KazeKaze93/sd-webui-style-organizer](https://github.com/KazeKaze93)** — source of the default category taxonomy
- **[Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo)** by Haoming02

---

## 📜 License

MIT — see [LICENSE](LICENSE)

---

<div align="center">

Made with ❤️ for the Stable Diffusion community

**[Report Bug](https://github.com/eduardoabreu81/sd-wildcard-composer-neo/issues)** • **[Request Feature](https://github.com/eduardoabreu81/sd-wildcard-composer-neo/issues)** • **[☕ Ko-fi](https://ko-fi.com/eduardoabreu81)**

<sub>More Forge Neo extensions at <a href="https://eduardoabreu81.github.io/">eduardoabreu81.github.io</a></sub>

</div>
