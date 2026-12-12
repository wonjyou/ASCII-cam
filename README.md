# ASCII CAM

**Try it live: [wonjyou.github.io/ASCII-cam](https://wonjyou.github.io/ASCII-cam/)**

[![ASCII CAM in COLOR mode, rendering a pond of koi as colored characters](docs/screenshot.png)](https://wonjyou.github.io/ASCII-cam/)

A real-time ASCII art webcam experiment built with vanilla JavaScript. Converts your live camera feed into a continuously updating character grid — no frameworks, no build step, one file.

---

## Getting Started

Open `index.html` in any modern browser over a secure context (HTTPS or `localhost`). Click **ENABLE CAMERA**, grant permission, and the feed begins immediately.

No installation or server required for local use. For sharing, host the file anywhere that serves HTTPS. This repo is published with GitHub Pages at https://wonjyou.github.io/ASCII-cam/.

---

## ASCII Modes

| Mode | Behaviour |
|---|---|
| **DENSITY** | Maps pixel brightness across a 16-character ramp (`' .,:;i!lI+*?%S#@'`). Dark pixels become sparse characters; bright pixels become dense ones. |
| **SINGLE** | One character fills all bright areas; dark areas remain empty. Choose the character from the dropdown. |
| **CUSTOM** | Enter your own character ramp. The first character represents the darkest pixels, the last the brightest. Example: `' .:-=+*#%@'` |

---

## Controls

### Panel

| Control | Description |
|---|---|
| **Mode** | Switch between DENSITY, SINGLE, and CUSTOM rendering modes |
| **Character** | *(SINGLE mode)* Pick a character from the dropdown — symbols, block elements, geometric shapes, and letters |
| **Ramp** | *(CUSTOM mode)* Type any string; brightness maps evenly left → right |
| **INVERT** | Flips the brightness mapping — bright areas become empty, dark areas fill with characters |
| **COLOR** | Tints each character with its source pixel's RGB color |
| **MIRROR** | Flips the feed horizontally for a natural selfie orientation |
| **Resolution** | Slider from 30 to 220 columns. Higher values produce finer detail with smaller characters |
| **CAPTURE ⊡** | Saves the current ASCII frame as a PNG |
| **▼ HIDE** | Collapses the control panel for a clean full-screen view |

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `H` | Hide / show the control panel |
| `I` | Toggle invert |
| `C` | Toggle color mode |
| `M` | Toggle mirror |
| `S` | Save snapshot |

---

## How It Works

```
Camera → <video> → sample <canvas> (cols × rows px) → getImageData()
  → ITU-R BT.709 luminance → character ramp index → fillText() → output <canvas>
  → requestAnimationFrame → repeat
```

**Brightness** is calculated using the perceptual luminance formula from ITU-R BT.709:

```
Y = 0.2126·R + 0.7152·G + 0.0722·B
```

This weights green most heavily (~71%), matching human visual sensitivity. A simple RGB average produces flatter, less convincing results.

**Resolution scaling** works by dividing the output canvas width by the column count to get a character cell width, then deriving the cell height using the font's measured width-to-height ratio (~0.60 for Courier Prime). This ensures character cells appear visually square in density regardless of resolution.

**Sampling** draws each video frame into a hidden canvas at `cols × rows` pixels — one pixel per character cell. `getImageData()` reads this tiny canvas, and each RGBA value maps to one ASCII character.

---

## Technical Details

- **No frameworks** — vanilla HTML, CSS, and JavaScript
- **Single file** — everything in `index.html`
- **Fonts** — [Courier Prime](https://fonts.google.com/specimen/Courier+Prime) (ASCII output) + [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) (UI) via Google Fonts
- **Rendering** — Canvas 2D API with `shadowBlur` for phosphor glow in mono mode
- **Performance** — `willReadFrequently: true` on the sample canvas context keeps pixel data in CPU memory for fast per-frame `getImageData()` calls
- **Camera** — `getUserMedia({ video: { facingMode: 'user' } })` — front camera preferred, no audio

---

## Browser Support

Requires a browser with support for:
- `MediaDevices.getUserMedia()`
- Canvas 2D API (`getImageData`, `fillText`)
- Must be served over **HTTPS** or **localhost** — camera access is blocked on plain HTTP

Works in all current versions of Chrome, Firefox, Edge, and Safari.
