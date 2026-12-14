# PixelExact

**PixelExact** is a 100% local, zero-dependency, single-file browser **Live Crop, Image Converter, Resizer & Optimizer Studio**.

Everything runs entirely on your device with **zero external network requests** — no CDN scripts, no external fonts, no uploads, and no tracking.

## Features

- **Inline Live Crop & Transform Studio**
  - Opens directly in the workspace as soon as you add an image (or click **Try sample image**).
  - **8-handle live crop box** with rule-of-thirds gridlines, aspect ratio presets (`Free`, `1:1`, `4:3`, `4:5`, `16:9`, `9:16`, `Target ratio`), and direct numeric `X / Y / Width / Height` pixel inputs.
  - **Real-time output preview canvas** updates live as you drag handles, alongside **Auto-convert live** and **Before / After split comparison**.
  - **Transforms & Focal Point:** Rotate 90° L/R, Flip H/V, and `Shift+Click` (or toggle **Focal**) to position the Smart Fit / Crop focal point.
- **Smart Studio Workflow**
  - **Quick Start Intent Chips:** Switch between *Optimize & Convert*, *Live Crop*, *Social / HD Resize*, and *Portal ≤ 100 KB* in one click.
  - **Organized Batch Settings:** Clean two-card layout (*Format & Compression* + *Resize & Framing*) with a collapsible *Advanced Options* drawer and `localStorage` persistence.
- **Formats Supported**
  - **Open:** PNG, JPG, WEBP, AVIF, GIF (with animated frame detection), BMP, ICO, SVG (crisp rasterization). Sniffed by magic bytes rather than trusting file extensions alone.
  - **Save as:** PNG, JPG, WEBP, AVIF (auto-detected per browser), 24-bit BMP (fast typed-array encoder), and square multi-size ICO (16–256 px).
- **Resizing & Optimization**
  - **Modes:** `Contain (pad)`, `Fit inside (no padding)`, `Crop (cover)`, `Stretch`, and `Smart Fit`.
  - **Sizing methods:** Exact `W × H`, Percentage (`%`), Max Long Edge, Width-only, Height-only, plus a **Don't upscale** guard.
  - **Resampling:** Fast multi-step halving canvas downscaler or sharp separable **Lanczos-3** resampler running off-thread in a Web Worker.
  - **Target max size (KB):** Binary-searches quality (and steps down dimensions if needed) to fit strict upload limits (e.g. `≤ 100 KB` portal photos).
  - **Built-in Store-only ZIP writer:** Packs multi-file downloads and complete **Favicon Packs** (`favicon.ico`, `16×16`, `32×32`, `180×180` Apple touch icon, `192×192`, `512×512`, `site.webmanifest`, and HTML snippet) completely offline.

## Privacy & Fidelity

- **Zero external requests:** Can be saved and opened offline directly via `file://` or hosted as a static `index.html`.
- **Metadata stripped:** Canvas re-encoding removes EXIF/GPS/ICC profiles on export, and cards notify you when source metadata was stripped.
- **EXIF orientation:** Decoded with `createImageBitmap(..., { imageOrientation: 'from-image' })`.
- **Safe concurrency:** Processes large queues 2–3 files at a time via an inline Web Worker (`OffscreenCanvas` when available, graceful main-thread fallback otherwise) and closes decoded bitmaps immediately after use.

## Usage

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) or serve the folder over any static HTTP server.
