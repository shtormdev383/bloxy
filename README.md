<div align="center">

# BLOXLY

### A community-driven experimental game platform

Games · Avatars · Friends · Chat · Creation

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

---

BLOXLY is an experimental Roblox-inspired platform built primarily with vanilla HTML, CSS, and JavaScript. The browser experience is designed around a single `index.html` file, without a frontend build step or package dependencies.

> **Unofficial fan project.** BLOXLY is not affiliated with Roblox Corporation and does not use Roblox source code or proprietary assets.

## Features

- 2D and 3D game experiences.
- User profiles and 3D avatars.
- Friends, direct messages, and community chat.
- Store, inventory, and trading concepts.
- Groups and a forum.
- A studio for creating levels.
- Interface customization.

Feature availability depends on the current project build. Some features require the optional backend.

## Quick start

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

For static hosting, publish the repository with GitHub Pages, Netlify, or Cloudflare Pages.

**Storage note:** in standalone mode, accounts, purchases, and studio data are stored in the browser's `localStorage`. This is local browser storage, not a secure hosted account system, and it does not automatically sync between devices.

## Optional multiplayer server

The Python backend uses aiohttp and WebSockets for shared features such as chat, friends, the arena, and the live forum.

```sh
pip install -r requirements.txt
python server.py
```

The local server is available at `http://localhost:8765` by default.

For public deployment, use a hosting environment configured for HTTPS/WSS and review the server's security settings. Free hosting plans may sleep or have storage limitations; check the provider's current terms.

## Optional Python client

The `python-client/` directory contains a separate Tkinter desktop client and its own simple TCP server. It is independent of the browser application.

## Security and transparency

See [SECURITY.md](SECURITY.md) for the project's security notes and [SHA256SUMS.txt](SHA256SUMS.txt) for file checksums. Review the code before deploying a public instance; this is an evolving experimental project, not a security-audited production service.

## License

Released under the [MIT License](LICENSE).

<div align="center">

**BLOXLY — PLAY. CREATE. CONNECT.**

</div>
