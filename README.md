<div align="center">

<img src="docs/art/jarvis-orb.gif" width="150" alt="JARVIS, a glowing orb of light that ripples as it speaks">

# Jarvis

### Your desktop, with a second brain.

**A voice-first AI desktop companion for macOS, Windows and Linux.**

<p>
<img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-desktop-1f883d?style=flat-square">
<img alt="Models" src="https://img.shields.io/badge/Gemini%20%C2%B7%20Claude%20%C2%B7%20ChatGPT%20%C2%B7%20local-models-d97757?style=flat-square">
<img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-0969da?style=flat-square">
</p>

**Fork maintained by Shabbir Ezzy.** Original project by Eric Tech; based on Roamies by Ken Kai.

[Website deployment guide](DEPLOY_VERCEL.md) · [Downloads](#downloads) · [Fork notice](FORK_NOTICE.md)

</div>

> **Attribution:** This is a fork of an existing open-source project. The inherited application code is not claimed as original work by this fork's maintainer. Upstream copyright notices, third-party credits and the AGPL-3.0 license are retained.

## Downloads

Visit the website for the download page. It reads the latest **published** GitHub Release and enables links only for installers that are actually attached to that release.

The included GitHub Actions release workflow builds these packages:

| Platform | Package | Architecture |
|---|---|---|
| macOS | `.dmg` | Apple silicon and Intel |
| Windows | `.exe` setup installer | x64 |
| Linux (beta) | `.AppImage`, `.deb`, `.rpm` | x86_64 |

The first release for this source snapshot must use tag `v0.2.12`, matching `showcase/tauri/src-tauri/tauri.conf.json`. The workflow creates a draft GitHub Release; publish the draft after checking its assets to make them visible on the website.

## What Jarvis does

Jarvis sees your screen, points, draws, clicks and calls tools, grounded in your second brain.

- Talk to Jarvis using the desktop shortcuts.
- Ask questions about your screen and get visual guidance.
- Use desktop actions and connected tools, with risky actions disabled by default.
- Use a notes folder as memory, including context, research and project notes.
- Connect Gemini, Claude, ChatGPT or compatible local models.

<p align="center"><img src="docs/art/jarvis-shows-you-how.gif" width="49%" alt="Jarvis rings the button to click"> <img src="docs/art/jarvis-explains.gif" width="49%" alt="Jarvis sketches an answer on screen"></p>

## Build from source

```bash
git clone https://github.com/Shabbir-369/jarvis.git
cd jarvis/showcase/tauri
(cd sidecar && npm ci && npm test)
./build.sh
```

Build requirements include Rust, Node.js 22+ and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). The GitHub Actions workflow builds each supported desktop target on its native runner.

## Second brain

Your notes folder is the memory. A typical folder can look like this:

```text
your-notes/
├── AGENTS.md
├── _context/
│   └── index.md
├── _raw/
├── _research/
├── projects/
│   └── index.md
└── .agents/
```

Every chat starts with your `AGENTS.md`. See [PRIVACY.md](PRIVACY.md) for details about what data stays on your computer and what is sent to the AI or voice providers you choose.

## Models

- Gemini — Google AI Studio key
- Claude — subscription/sign-in
- ChatGPT — subscription/sign-in
- Local — Ollama, LM Studio or another compatible server

Local models need vision, tool calls and a 32k+ context window for the full experience.

## Safety

Risky actions start off. Defaults include:

```json
{
  "allowActions": false,
  "skipAllow": false,
  "rawReadOnly": true,
  "telemetry": false
}
```

Data goes only to the model and services you choose. Read [PRIVACY.md](PRIVACY.md) before configuring providers or enabling desktop actions.

## Deploy the website

The website is a static page and is ready for Vercel. Follow [DEPLOY_VERCEL.md](DEPLOY_VERCEL.md). Update `site-config.js` if you use a different GitHub repository name.

## Credits and license

- Original Jarvis project and modifications: [Eric Tech](https://github.com/EricTechPro/jarvis)
- Based on [Roamies](https://github.com/KenKaiii/Roamies) by Ken Kai
- Agent framework: Ken Kai's [gg-framework](https://github.com/KenKaiii/gg-framework)
- Artwork by Ken Kai
- Fork maintainer: Shabbir Ezzy (website, deployment and distribution setup)
- License: [AGPL-3.0](LICENSE). Share source when distributing covered modifications.
- Other licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

Not affiliated with Marvel, Disney or Valve. Please retain all original copyright, attribution and license notices when redistributing this fork.
