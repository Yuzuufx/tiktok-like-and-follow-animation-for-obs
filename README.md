[tiktok_live_obs_overlay_studio_readme.md](https://github.com/user-attachments/files/36778298/tiktok_live_obs_overlay_studio_readme.md)
# TikTok Live OBS Overlay Studio — Like & Follow

A standalone, zero-dependency HTML studio for designing, previewing, and exporting **100% transparent, animated Like & Follow CTA overlays** tailored for **TikTok Live** and **OBS Studio**.

Built as a single self-contained HTML file (`like and follow animation customized.html`), it lets you customize your overlay visually in real time and export a ready-to-use OBS Browser Source file with no build tools, servers, or external assets required.

---

## ✨ Features

* **Real-Time Live Preview Studio**: Side-by-side controls and live preview iframe supporting both **9:16 TikTok (`1080×1920`)** and **16:9 Stream (`1920×1080`)** aspect ratios.
* **TikTok Safe-Zone Overlay**: Toggleable mockup HUD showing the top streamer pill, right-side action buttons, and bottom chat area so you can keep your overlay clear of TikTok's native UI.
* **Scene Background Toggles**: Test readability over *Dark Stream*, *Bright Scene*, or *Transparent Grid* backgrounds.
* **Creator Identity**:
  * Custom TikTok `@handle` and ring badge text (e.g., `LIVE`).
  * Optional profile picture upload (automatically center-cropped and compressed to a crisp `160×160` WebP data URI) or automatic monogram fallback.
* **4 Built-in Visual Themes**:
  * **TikTok Neon** (Signature Pink & Cyan)
  * **Cyber Holo** (Electric Cyan & Hot Magenta with HUD corner ticks)
  * **Liquid Rose** (Soft Rose & Blush)
  * **Arcade Pop** (High-contrast Retro Border & Hard Shadow)
* **3 Card Layouts**:
  * **Banner Pill**: Sequenced 2-act morphing card (Heart Tap → Avatar Follow → Dual Lockup).
  * **Compact Dual**: Sleek side-by-side Like & Follow badge.
  * **Vertical Hero**: 9:16 native pop card with floating avatar.
* **Full Motion & Particle Engine**: Canvas-powered heart bursts, expanding shockwave rings, confetti/star celebrations, chromatic aberration glitch pulses, glass glint sweeps, and an animated tap cursor.
* **Synthesized Sound Effects (Optional)**: Built-in Web Audio API tap pops, chimes, and whooshes with adjustable volume (no external `.mp3`/`.wav` files needed).
* **Flexible Export Options**:
  * **One-Click Download**: Generates a standalone `<handle>-obs-like-follow.html` file with your settings baked in.
  * **URL Query String Copy**: Copy a query string to dynamically override settings on the fly.

---

## 🚀 Quick Start

1. **Open the Studio**: Double-click `like and follow animation customized.html` to open it in any modern web browser (Chrome, Edge, Firefox, Safari).
2. **Customize**: Adjust your handle, upload an avatar, choose a theme, layout, position, timing, and custom call-to-action text.
3. **Preview**: Use the toolbar buttons (**Replay Full**, **Like Burst**, **Follow Pop**) to test the animations.
4. **Export**: Click **Download Ready OBS File (.html)** at the bottom of the left sidebar.

---

## 🎥 Setting Up in OBS Studio

1. In OBS Studio, go to your **Sources** panel and click **`+`** → **Browser**.
2. Name your source (e.g., `TikTok Like & Follow Overlay`) and click **OK**.
3. Check **Local file** and browse to the exported `.html` file (e.g., `yourname-obs-like-follow.html`).
4. Set the dimensions to match your canvas:
   * **TikTok Live (Vertical)**: Width `1080`, Height `1920`
   * **Standard Stream (Horizontal)**: Width `1920`, Height `1080`
5. Click **OK**. The background is **100% transparent** by default—no chroma key needed!

> **Tip for Manual / Hotkey Mode:** If you set *Repeat Interval* to **Manual / Hotkey Only**, right-click the Browser Source in OBS, select **Interact**, and press keys `1`, `2`, or `3` to trigger animations on demand.

---

## ⌨️ Hotkeys & JavaScript API

When the exported overlay is loaded (via OBS Interact or in a browser), you can control it with the keyboard or via `window.tiktokOverlay`:

| Trigger | Action |
| :--- | :--- |
| Key `1` / `window.tiktokOverlay.playSequence('full')` | Play full Like + Follow sequence |
| Key `2` / `window.tiktokOverlay.triggerLike()` | Play Tap Like burst only |
| Key `3` / `window.tiktokOverlay.triggerFollow()` | Play Follow button animation only |

---

## 🔗 URL Query String Overrides

You can override the overlay configuration directly in the URL (or use the **Copy URL Query String** button in the studio):

| Parameter | Example Values | Description |
| :--- | :--- | :--- |
| `user` / `handle` | `@yourname` | Creator TikTok handle |
| `theme` | `tiktok-neon`, `cyber-holo`, `liquid-rose`, `arcade-pop` | Visual theme |
| `layout` | `banner`, `compact`, `hero` | Card layout |
| `position` | `lower-safe`, `upper-mid`, `top-center`, `center`, `bottom-center`, `bottom-left`, `bottom-right`, `top-left`, `top-right` | Screen placement |
| `scale` | `0.6` – `1.6` | Overlay scale multiplier |
| `mode` | `full`, `like`, `follow` | Animation sequence mode |
| `interval` | `0` (continuous), `15`, `30`, `60`, `120`, `-1` (manual) | Repeat interval in seconds |
| `sound` | `1` / `0` (`true` / `false`) | Enable Web Audio SFX |
| `volume` | `0.05` – `1.0` | SFX volume level |

**Example:**
```text
?user=@alex99&theme=cyber-holo&layout=compact&position=lower-safe&scale=1.1&mode=full&interval=30&sound=1&volume=0.35
```

---

## 🛠️ Tech Stack

* **HTML5 / CSS3** (CSS Custom Properties, `@property` conic-gradient animations, Backdrop Filter glassmorphism)
* **Vanilla JavaScript (ES6+)**
* **HTML5 Canvas 2D API** (Particles, shockwaves, floating labels)
* **Web Audio API** (Zero-dependency procedural sound effects)
