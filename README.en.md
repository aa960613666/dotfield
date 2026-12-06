# DotField · Dot Pattern Generator

[简体中文](README.md) | [English](README.en.md)

**A single-file, zero-dependency dot pattern generator — opens and runs instantly in your browser.**

纯前端单文件点阵图案生成器 —— 零依赖、零构建、打开即用。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Online Demo](https://img.shields.io/badge/Online%20Demo-GitHub%20Pages-blue)](https://aa960613666.github.io/dotfield/)

![Screenshot](docs/screenshot.png)

---

## ✨ Features

- **32 templates** — galaxy rings, sawtooth rings, sunflower, rose curve, Lissajous, circle packing, organic scatter, Truchet tiles… click to apply
- **17 layout modes** — concentric rings, grid, hexagon, spiral, radial rays, Truchet tiles, blue-noise scatter, circle packing and more
- **28 outline shapes** — circle, square, star, heart, gear, moon, shield… fill any built-in shape with dots, or import custom SVG/PNG icons (200k+ open-source icon library)
- **14 size rules** — radial gradient, diamond tiers, spotlight, stripes, checkerboard, stepped bands, random…
- **Works library** — in-app save/load (persisted via localStorage) with a thumbnail card gallery; click to restore
- **Icon library** — 8 built-in open-source icon sets (Material / Phosphor / Tabler / Lucide…), served via a China-friendly mirror
- **Export** — PNG (2×) / SVG (scalable vector) / copy to clipboard

## 🚀 Getting Started

**Option 1: Use it online** (recommended)

👉 [https://aa960613666.github.io/dotfield/](https://aa960613666.github.io/dotfield/)

**Option 2: Run locally**

No dependencies, no build step — just download `index.html` and open it in a browser.

## 🖼️ Examples

| | |
|---|---|
| ![Sunflower](docs/preview-sunflower.png) | ![Galaxy rings](examples/galaxy-dark.svg) |

## 🛠️ Technical Notes

- **A single HTML file**, zero external JS/CSS dependencies (icon data is fetched on demand from CDN)
- Canvas preview + SVG export share one deterministic rendering pipeline (fixed random seed — the same parameters always produce the same pattern)
- All geometry is computed in a normalized space, so exports scale automatically
- Icon data source: `registry.npmmirror.com` (China-direct) → Iconify API (fallback), switched automatically
- Works library persists via localStorage

## 📁 Project Layout

```
├── index.html          # The generator — all code lives in this single file
├── README.md           # 简体中文文档
├── examples/           # Example outputs
└── docs/               # Screenshots for the README
```

## 📖 Usage

1. Pick a starting point from **Templates**, or combine **Layout × Shape × Size Rule** yourself
2. Drag the sliders for live canvas preview
3. Hit **Save** to keep it in the works library, or **Export PNG / SVG** to take the result away
4. Want to reproduce a reference image dot by dot? Try the **trace reference image** tool

## 📄 License

[MIT](LICENSE)
