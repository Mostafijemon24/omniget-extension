<p align="center">
  <img src=".github/assets/banner.jpg" alt="OmniGet Extension — find downloadable media on any page and send it to the OmniGet desktop app" width="100%">
</p>

<h1 align="center">OmniGet Browser Extension</h1>

<p align="center">
  <b>Finds downloadable media on the page you are viewing and sends it to the OmniGet desktop app in one click.</b>
</p>

<p align="center">
  <a href="https://github.com/Mostafijemon24/omniget-extension/releases"><img src="https://img.shields.io/github/v/release/Mostafijemon24/omniget-extension?label=release&color=EF4444" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/version-0.4.2-EF4444" alt="Version 0.4.2">
  <img src="https://img.shields.io/badge/Chrome%20%7C%20Edge-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white" alt="Chrome and Edge, Manifest V3">
  <img src="https://img.shields.io/badge/Firefox-109%2B-FF7139?logo=firefoxbrowser&logoColor=white" alt="Firefox 109 or newer">
  <img src="https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-555" alt="Windows, macOS and Linux">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#development">Development</a>
</p>

<p align="center">
  <img src="chrome/docs/onboarding-found.png" alt="The extension popup showing that the OmniGet desktop app was found" width="420">
</p>

## Features

- **One-click send** — the toolbar button sends the current page or detected media to the OmniGet desktop app.
- **Media detection** — a media sniffer finds video and audio streams on the page, groups HLS variants and estimates their size.
- **Deep search** — optional deeper scanning for media that is loaded after the page opens.
- **Right-click menu** — send links and media from the context menu.
- **Works with your session** — cookies for the current site can be shared with the desktop app so downloads that need a sign-in still work.
- **H.264 preference** — optional toggle to prefer H.264 streams for wider player support.
- **No pairing screen** — the extension finds the desktop app on its local port automatically; the app can stay in the system tray.

Supported sites include YouTube, Instagram, TikTok, X (Twitter), Reddit, Twitch, Pinterest, Bluesky, Telegram, Vimeo, Bilibili, SoundCloud, Udemy and Hotmart, plus generic media on any page.

## Install

1. Install and run the [OmniGet desktop app](https://github.com/Mostafijemon24/omniget/releases) once. It can stay in the tray.
2. Download the ZIP for your browser from [Releases](https://github.com/Mostafijemon24/omniget-extension/releases) and unzip it.
3. Load it:

| Browser | Steps |
| --- | --- |
| **Chrome / Edge** | Open `chrome://extensions` or `edge://extensions` → turn on **Developer mode** → **Load unpacked** → select the unzipped folder |
| **Firefox** | Open `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on** → select `manifest.json` in the unzipped folder |

## How it works

```mermaid
flowchart LR
    P[Web page] -->|media sniffer + detect| E[OmniGet extension]
    E -->|local bridge<br/>127.0.0.1:47720–47729| A[OmniGet desktop app]
    A --> D[Download on your computer]
```

The extension hands media to the desktop app over a local bridge on `localhost` (ports 47720–47729); the download itself runs in the app on your computer.

## Development

```text
chrome/    Manifest V3 build for Chrome and Edge
firefox/   Manifest V3 build for Firefox (gecko id, min version 109)
sync.mjs   copies the shared source files from chrome/ to firefox/
```

Edit the shared files under `chrome/src/`, then run:

```bash
node sync.mjs
```

## Credits

The OmniGet project was created by [tonhowtf](https://github.com/tonhowtf/omniget). This repository maintains the browser extension for [Mostafijemon24/omniget](https://github.com/Mostafijemon24/omniget).

## License

Released under the [GNU General Public License v3.0](LICENSE), the same licence as the OmniGet project.

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
