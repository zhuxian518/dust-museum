<div align="center">

# Dust Museum · 吃灰博物馆 🏛️

**Turn the things you wrongly bought into a permanent collection — and let this ever-greyer wall talk you out of the next impulse buy.**

[![License](https://img.shields.io/badge/license-Not_provided-lightgrey)](#license)
[![Platform](https://img.shields.io/badge/Platform-Web_/_Xiaohongshu_Mini_Tool-3B6D11)]

English · [中文](README.md)

[**Live demo**](https://dust-museum-1024.app.workbuddy.host/?sharecode=FJYUST4BF2) · [Core mechanics](#core-mechanics) · [Design philosophy](#design-philosophy) · [Run locally](#run-locally)

</div>

A purely front-end "anti-consumerism experiment": whatever you bought by mistake, photograph it and "donate" it to the museum. The photo automatically gathers dust and fades with the real number of days; the system produces a **cost-per-use verdict** for each exhibit and converts it into "how many days you worked for this". Items go in but never come out — no redemption.

**A 1024 Build Challenge entry · built in full collaboration with the WorkBuddy AI partner**

## Core Mechanics

| System | Description |
|---|---|
| 📸 **Donate to the museum** | Photo + price + category + reason for buying; entry in 30 seconds; a donation certificate is generated automatically (Canvas) |
| 🌫️ **Dust filter** | `dust(days)`, a pure function mapped to a CSS filter: full color on day 1, nearly grey by day 210 — time itself is the punishment |
| 💸 **Cost per use** | Price ÷ max(uses, 1), converted to workdays at an hourly rate (monthly salary ÷ 176 h) |
| 🚪 **Exhibition halls** | 8 purchase reasons each get a hall (following the crowd / grand plans / big sale / everyone has one / momentary impulse / gift / rabbit hole / ideal life) + a special exhibit of unopened items + the star piece |
| 🎫 **Shareable artifacts** | Donation certificate / exhibit postcard (randomly re-stamped each time, with a registry number) / ticket stub, generated live on Canvas |
| 🆘 **Impulse first-aid** | Open the collection ledger before checkout; counts the impulses you resisted |
| ⚙️ **Customization** | Categories (18 presets) and purchase reasons (8 presets) can both be extended; custom reasons get their own hall and are auto-signed "a fleeting ××" |

## Design Philosophy

**"Data is the UI"**: the user enters only 7 raw fields (name / price / category / reason / uses / photo / date); every statistic — cost per use, days of dust, total involved, reason share — is derived live by `stats()`. Storage holds only facts, never opinions, so nothing can drift out of sync.

**"Time is the punishment"**: no pop-up preaching — the photo itself fades with the days. The dust filter is a pure function: days in, greyness out; fair and irreversible.

**"In, never out"**: there is no delete entry (only a museum-wide clear in the curator's office). The fact of a bad purchase cannot be undone; the product mechanism and its persona agree.

**"Parody, not preaching"**: every category gets a material-metaphor label (designer toys → "resin, paint, and a place in the cabinet's establishment"); every purchase reason gets a curator's note (Ideal Life hall → "The moment you bought them, you had already become someone else. Then you changed back."). The museum's solemn tone displays the wreckage of consumerism; the humor is the deterrent.

## Run Locally

No build step; point any static server at this directory:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Tech Stack

- **Zero-dependency single page**: vanilla HTML/CSS/JS (ES5 style, Chrome 61+ baseline), no framework, no build
- **localStorage persistence**: a single key `dustMuseum.v3` holds all data, with a versioned migration path via `upgrade()`; user data is never overwritten
- **Canvas 2D**: three renderers for certificate / postcard / ticket; photos are compressed on entry (640 px, JPEG q0.72)
- **Dust filter**: a composed CSS filter; pure function, no side effects
- **Works offline**: no network requests at all (Xiaohongshu mini tool container build); update checks self-detect in the web environment

### Xiaohongshu mini tool build

This repository also targets the [Xiaohongshu mini tool container spec](https://miniapp-sandbox.xiaohongshu.com/minitool/doc):

- Script is external (the container's CSP forbids inline scripts); no `window.prompt` / `navigator.clipboard` or other banned APIs
- Saving images prefers the official bridge `window.xhs.miniTool.saveImageToPhotosAlbum`
- Package output: `index.html + app.js` at the ZIP root, whole package < 30 KB (limit 10 MB)

## Project Structure

```
├── index.html    # The single page entry (structure + styles)
├── app.js        # All logic (data layer / rendering / Canvas drawing / version management)
└── assets/       # Icons and cover (non-runtime assets)
```

## Changelog

The full log lives in `CHANGELOG` inside [`app.js`](./app.js) (the same source as the in-page "What's new"). Summary:

| Version | Date | Highlights |
|---|---|---|
| v3.3.0 | 2026-10-25 | Xiaohongshu mini tool container adaptation; official save-to-album bridge |
| v3.2.5 | 2026-10-25 | Postcard "another one" randomly re-stamps |
| v3.2.4 | 2026-10-25 | Fixed "another one" losing the user's photo |
| v3.2.0–3.2.3 | 2026-10-25 | Categories extended to 18 + custom; reasons extended to 8 + custom; swipe gestures |
| v3.1.0 | 2026-10-25 | Version update mechanism; demo-mode data protection |
| v3.0.0 | 2026-10-25 | "In, never out" finalized |

## Privacy

All data lives only in the user's browser (localStorage). **No backend, no account, no network requests of any kind**; single-device use.

## License

The original README declared MIT, but the repository ships no LICENSE file and the licensing text is incomplete; confirm with the maintainer before reuse.
