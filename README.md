<div align="center">

# Meridian Lookbook: Interactive SS27 Runway Experience

[![GitHub Repo](https://img.shields.io/badge/GitHub-Meridian--lookbook-181717?style=flat&logo=github&logoColor=white)](https://github.com/pabitralenka07/Meridian-lookbook)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat&logo=javascript&logoColor=black)](app.js)
[![JSON](https://img.shields.io/badge/Catalog-JSON-000000?style=flat&logo=json&logoColor=white)](native-catalog.json)

**A zero-dependency interactive fashion lookbook and styling-bag preview built with HTML5 Web Components, CSS3, and vanilla ES6+ JavaScript.**

<!-- TODO: add hosted live demo URL -->
[Architecture](#-system-architecture) • [Quick Start](#-quick-start-local-development) • [Key Features](#-key-features)

</div>

<!-- TODO: add desktop and mobile preview screenshots -->

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Quick Start (Local Development)](#-quick-start-local-development)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🚀 Overview

Meridian Lookbook showcases six head-to-toe looks from the Meridian SS27 capsule (`12` unique garments and footwear pieces) in an interactive studio stage paired with a synchronized styling bag.

- **Explore the Runway**: Drag, swipe, scroll-wheel, or keyboard-navigate through all six looks in a 3D perspective ring on desktop or a classic queue on mobile.
- **Inspect Every Piece**: Open Look View to trigger a FLIP transition and zoom the camera directly onto numbered garment pins (`1`–`3`) with live card highlighting.
- **Shop & Bundle Locally**: Pick garment sizes (`S`–`XL`), waist sizes (`28`–`36`), or shoe sizes (`40`–`46`), automatically apply `10%` 3-piece look bundle savings, and save pieces in `localStorage`.
- **Export Your Shortlist**: Download a plain-text outfit shortlist (`runway-outfit-shortlist.txt`) directly from the native `<dialog>` styling bag with zero backend or checkout required.

---

## ✨ Key Features

### 1. Critically-Damped Runway Physics & Presentation Modes
- **Four Presentation Modes**: Supports `ring` (desktop default via `data-style="ring"`), `classic` (mobile default via `data-mstyle="classic"`), `cinema` / `line`, and `scroll` inside the `<runway-section>` custom element.
- **Spring Physics Engine**: Uses critically damped springs (`C = 2 * Math.sqrt(K)`) with three integration substeps per frame and `soft` (`60`), `balanced` (`95`, active default), and `snappy` (`160`) feel presets.
- **Multi-Input Navigation**: Handles pointer dragging with release-velocity momentum, horizontal trackpad swipes (`45px` threshold with `520ms` lock), `ArrowLeft` / `ArrowRight` keyboard controls, and `5000ms` (`data-speed="5000"`) autoplay that pauses on hover or user engagement.
- **Canvas Foot Alignment**: Probes each look cutout on a `48px`-wide offscreen `<canvas>` (`alpha > 40`) in `findFeet()` to compute `--rw-foot`, grounding every model flush with its floor shadow.

### 2. Look View Lightbox & Pin Camera Zoom
- **FLIP Lightbox Transition**: Opening Look View morphs the active hero figure from its exact stage bounding box into the full-height lightbox stage using `flip()`.
- **Pin-Focused Camera Push**: Clicking a pin or product card in Look View zooms to `2.3x` on desktop (`2.0x` on viewports `< 750px`), pans the selected pin into focus, and counter-scales pins by `1 / var(--mr-z, 1)` to keep tooltips sharp.
- **Bidirectional Highlighting**: Hovering or selecting a piece dot highlights the matching product card in `.rw__panel` (and vice versa), with custom trailing drag/view cursors on fine-pointer desktops.

### 3. Synchronized Styling Bag & Bundle Pricing
- **Persistent Client Storage**: `RunwayBag` validates variant IDs against `native-catalog.json` and stores up to `50` entries (max quantity `20` per variant) under the `meridian-ss27-bag` `localStorage` key.
- **Live Panel Synchronization**: Dispatches `runway:bag-change` custom events whenever the bag renders or an item is removed, keeping `.is-added` cards, `aria-label`s, and `.is-complete` look buttons in sync across views and reloads.
- **Automatic 10% Bundle Discount**: `computeBundleDiscount()` inspects `catalog.looks` and deducts `10%` across every complete 3-piece look in the bag subtotal and exported shortlist.
- **Responsive Variant Pickers**: Renders inline size pills on desktop (`>= 750px`) and moves pickers into a body-level bottom sheet (`.rw-sheet-host`) on mobile (`<= 749px`), stepping sequentially through unselected sizes during "Add full look".

### 4. Studio Grid HUD & Accessibility
- **Technical HUD Overlay**: Styled with the Meridian "Grid" slate studio skin (`style.css`), featuring live `MutationObserver`-driven JSON status readout (`[data-mr-idx]`, `[data-mr-name]`) and responsive tablet/mobile breakpoints.
- **Accessible Controls**: Provides `aria-live="polite"` status announcements, semantic `<dialog>` modal handling, focus restoration, and full `prefers-reduced-motion: reduce` support.

---

## 🏗️ System Architecture

```text
+-----------------------------------------------------------------------------+
|                              Browser Runtime                                |
|                                                                             |
|  +---------------------------+        runway:bag-change       +-----------+ |
|  | <runway-section>          | <----------------------------> | RunwayBag | |
|  | (RunwaySection in app.js) |                                | (app.js)  | |
|  |                           |        cartAdd(items)          |           | |
|  | - Spring & Ring/Classic   | -----------------------------> | - Dialog  | |
|  | - FLIP Look View & Zoom   |                                | - Bundle  | |
|  | - Canvas findFeet()       |                                |   10% Off | |
|  | - Inline / Sheet Pickers  |                                | - Export  | |
|  +-------------+-------------+                                +-----+-----+ |
|                |                                                    |       |
|                v                                                    v       |
|    +-----------------------+                        +---------------------+ |
|    | DOM & CSS Skin        |                        | Browser Storage &   | |
|    | index.html + style.css|                        | Blob Download       | |
|    +-----------------------+                        +----------+----------+ |
+----------------|-----------------------------------------------|------------+
                 | HTTP GET (src / srcset / @font-face)          | HTTP GET
                 v                                               v
      +---------------------+                        +-----------------------+
      | assets/             |                        | native-catalog.json   |
      | - look-1..6 (*.webp)|                        | - 6 looks             |
      | - p-* (*.webp)      |                        | - 12 items & variants |
      | - meridian-*.svg    |                        +-----------------------+
      | - inter-600.woff2   |
      +---------------------+
```

---

## 💻 Technology Stack

| Layer | Technologies | Responsibility |
| :--- | :--- | :--- |
| **Markup** | HTML5 (`index.html`), `<runway-section>`, `<dialog>` | Semantic runway stage, 6 look panels, variant pickers, and styling bag modal |
| **Styling** | CSS3 (`style.css`), CSS Grid, Flexbox, Custom Properties, `@keyframes`, `color-mix()` | Responsive stage/panel layout, slate studio HUD skin, bottom sheet, and motion rules |
| **Logic & Physics** | Vanilla JavaScript ES6+ (`app.js`), Web Components (`HTMLElement`), Canvas 2D | Critically-damped spring queue, FLIP lightbox zoom, `findFeet()`, and bag state sync |
| **Data** | JSON (`native-catalog.json`) | Product catalog (`6` looks, `12` items), prices, size options, and variant IDs |
| **Media & Typography** | WebP (`640w` / `1080w`), SVG, WOFF2 (`Inter` weight `600`) | Cutout look imagery, garment thumbnails, Meridian brand vector marks, and heading font |

---

## 📂 Project Directory Structure

```text
Project Meridian/
├── index.html                  # Main document: header, <runway-section> looks/panels, bag <dialog>
├── style.css                   # Core runway layout, responsive breakpoints, and Grid studio skin
├── app.js                      # RunwayBag module, RunwaySection Web Component, and Look View zoom
├── native-catalog.json         # Look definitions, product metadata, prices, and variant IDs
├── LICENSE                     # MIT License text
├── README.md                   # Project documentation
├── .gitignore                  # Ignores macOS .DS_Store files
└── assets/                     # Static media and bundled font assets
    ├── inter-600.woff2         # Bundled Inter SemiBold (600) webfont
    ├── meridian-logo.svg       # Header brand wordmark SVG
    ├── meridian-mark.svg       # Favicon brand mark SVG
    ├── look-1-640.webp         # Look 1–6 model cutouts (640w & 1080w responsive WebP pairs)
    ├── look-1-1080.webp
    └── p-*.webp                # 12 product thumbnails (knit, hoodie, blazer, bomber, tee, jacket, denim, cargo, footwear)
```

---

## ⚡ Quick Start (Local Development)

Because `RunwayBag` loads `native-catalog.json` via `fetch()`, the site must be served over HTTP rather than opened directly with `file://`.

### Prerequisites

- A modern web browser with ES6+, Custom Elements (`customElements.define`), CSS Grid, and `color-mix()` support.
- **Python 3** (pre-installed on macOS/Linux) or **Node.js** (`npx serve`).

### 1. Clone the Repository

```bash
# Clone the repository and enter the project directory
git clone https://github.com/pabitralenka07/Meridian-lookbook.git
cd Meridian-lookbook
```

### 2. Start a Local Static Server

**Option A — Python 3 (recommended):**

```bash
# Serve the project root on port 8080
python3 -m http.server 8080
```

- Application URL: `http://localhost:8080`

**Option B — Node.js:**

```bash
# Serve the project root using serve
npx serve .
```

- Application URL: open the `http://localhost:...` URL printed in your terminal (typically `http://localhost:3000`).

---

## 🤝 Contributing

Contributions, bug fixes, and visual refinements are welcome.

1. **Fork** the repository on GitHub.
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Commit your changes** with a clear, descriptive message:
   ```bash
   git commit -m "Add descriptive commit message"
   ```
4. **Push** your branch to your fork and **open a Pull Request** against `main`.

---

## 📄 License

Meridian Lookbook is open-source software licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- **Inter (`600`)** — Bundled in `assets/inter-600.woff2` for navigation and display headings.
- **Web Platform APIs** — Built directly on native Custom Elements, `HTMLDialogElement`, `CanvasRenderingContext2D`, `IntersectionObserver`, `ResizeObserver`, `MutationObserver`, and `localStorage` with zero external runtime dependencies.
- **Shields.io** — Documentation badges in this README.

---

<div align="center">

### 👤 Author

**Pabitra Lenka**

[![GitHub](https://img.shields.io/badge/GitHub-pabitralenka07-181717?style=flat&logo=github)](https://github.com/pabitralenka07)

<!-- TODO: add LinkedIn / portfolio / email -->

⭐ If you find this project useful, please give it a star!

</div>
