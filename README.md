# ChatGPT Desktop for macOS

A lightweight macOS wrapper for [ChatGPT](https://chatgpt.com) built with Electron.

- **Persistent login** — sign in once, stay signed in forever
- **Native macOS feel** — hidden titlebar, dock icon, standard menus
- **Voice chat** — full support for ChatGPT's voice mode
- **Lightweight** — no bundled browser, uses your system Chromium via Electron

---

## Quick Start (run from source)

> Requires [Node.js](https://nodejs.org) (v18 or later)

```bash
git clone https://github.com/homoohno-coder/chatgpt-desktop.git
cd chatgpt-desktop
npm install
npm start
```

---

## Build a standalone .app

```bash
npm run build
```

The finished `.app` and `.dmg` files will appear in the `dist/` folder.
Supports both **Apple Silicon (arm64)** and **Intel (x64)** Macs.

---

## How it works

The app loads `https://chatgpt.com` inside an Electron `BrowserWindow` using the `persist:chatgpt` session partition.
This stores your cookies and login session on disk so you stay signed in across restarts — exactly like a real browser.

---

## Requirements

- macOS 11 (Big Sur) or later
- Node.js 18+ (only needed to build from source)
