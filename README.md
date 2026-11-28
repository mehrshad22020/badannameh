**English** | [فارسی](README.fa.md)

<div dir="ltr">

# Badannameh 🫀 — Interactive 3D Human Anatomy Atlas (Persian)

![Live demo](https://img.shields.io/badge/Live_demo-GitHub_Pages-2ea44f)
![Code license](https://img.shields.io/badge/Code_License-MIT-blue)

**Badannameh** is a complete Persian-language, right-to-left anatomy learning site built around a **real 3D human body model** — the BodyParts3D atlas with 2,234 anatomical meshes — plus a brain explorer, deep dives into each organ, 2D diagrams, and a quiz bank. No frameworks, no build step: plain JavaScript and Three.js.

🔗 **Live demo:** [mehrshad22020.github.io/badannameh](https://mehrshad22020.github.io/badannameh/)

> The UI is entirely in Persian (RTL). The 3D model itself is interactive regardless of language — rotate, zoom, and click any structure.

<!-- TODO: add a demo GIF here — e.g. ![](.github/demo.gif) -->

## ✨ Features

| | |
|---|---|
| 🧬 **Real 3D model** | BodyParts3D atlas — 2,234 anatomical meshes; rotate, zoom, pan, click any structure |
| 🎯 **Isolate & explode** | Selected structures detach from the body; layer-explosion slider; tidy grid layout mode |
| 🧠 **Brain explorer** | Thalamus, hippocampus, amygdala, cerebellum… genuinely separable in 3D + 2D views |
| ♀ ♂ **Female & male** | Sex toggle + a detailed female reproductive system section (10 parts) |
| 🔍 **Smart search** | Type "قلب" (heart) → every 3D heart part detaches and opens with a Persian description |
| 🔬 **Real content** | Persian descriptions, component lists, and clinical notes for named atlas structures |
| 📝 **Quiz** | 75 categorized questions with answer explanations and score history |
| ⚡ **Performance** | Conditional per-system rendering, switchable quality, markers for small parts |

## 🛠 How it's built

- **Vanilla JavaScript, no framework** — a tiny router drives the pages (`js/app.js`)
- **Three.js** engine (`js/v3d.js`) with a custom binary atlas loader, per-part state shaders, raycast picking, isolate/explode/grid modes
- **Content as data** — organs, brain structures, glossary, and quiz live in `js/data-*.js` modules; adding a description means adding one object
- **2D diagrams** as inline SVG strings (`js/svg-*.js`)
- **Self-hosting** — a deploy script for nginx + Let's Encrypt is included under `deploy/`

## ▶️ Run locally

```bash
git clone https://github.com/mehrshad22020/badannameh.git
cd badannameh
python -m http.server 8080
# open http://localhost:8080
```

The 3D view needs a local server — the model files are loaded with `fetch`.

## 📜 License & credits

- **Code:** MIT — see [LICENSE](LICENSE)
- **3D model data:** [BodyParts3D](https://lifesciencedb.jp/bp3d/) © DBCLS — CC-BY 4.0
- **Illustrations:** Blausen Medical (CC-BY 3.0) and Gray's Anatomy plates (Public Domain) — full list in `assets/img/CREDITS.md`
- **Fonts:** Vazirmatn, Lalezar, Space Grotesk (OFL, via CDN)

## ⚠️ Disclaimer

Badannameh is a public educational resource and is not a substitute for academic textbooks or medical advice.

</div>
