# Marwan Summakieh

Full-stack and systems engineer in Copenhagen. I build web apps, games, and a controller-only console OS for PC hardware, and my MSc thesis work is on simulated prosthetic vision.

[Portfolio](https://marwansummakieh.me) · [All repositories](https://github.com/MarwanSummakieh?tab=repositories) · [PC1 roadmap](https://github.com/users/MarwanSummakieh/projects/3)

**Languages and tools:** TypeScript, JavaScript, Python, C#, GDScript, Go, C · React, Next.js, Node.js, FastAPI · Unity, Godot · Linux, Docker, Vercel

---

### Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/pc1-os">PC1</a></h4>
      A console experience on PC hardware: boot into a custom Linux shell, then install and play games, browse the web and manage files using <b>only a controller</b>.
      Components:
      <a href="https://github.com/MarwanSummakieh/pc1-shell">shell</a> ·
      <a href="https://github.com/MarwanSummakieh/pc1-controllers">controllers</a> ·
      <a href="https://github.com/MarwanSummakieh/pc1-installers">installers</a> ·
      <a href="https://github.com/MarwanSummakieh/pc1-services">services</a> ·
      <a href="https://github.com/MarwanSummakieh/pc1-fdm">downloads</a>
      <br><br><sub>GDScript · Python · C · Yocto · <a href="https://github.com/users/MarwanSummakieh/projects/3">roadmap</a></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/neon-frontier">Neon Frontier</a></h4>
      A single-player military RTS with two original factions, 52 unit and structure variants and a contested river valley. Build supply lines, research technology and break the enemy's defenses.
      <br><br><sub>C# · Unity 6 · <a href="https://github.com/MarwanSummakieh/neon-frontier/releases/latest">Windows demo</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/storyroom">Storyroom</a></h4>
      A realtime collaborative novel-writing workspace with live cursors, scene chat, a story bible and CRDT-backed editing, so co-authors can write the same scene at once.
      <br><br><sub>TypeScript · Next.js · TipTap · Yjs · Hocuspocus · Prisma</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/prosthetic-vision-simulator">Simulated Prosthetic Vision</a></h4>
      MSc thesis work: real-time, depth-based walkable-space encoding for simulated prosthetic vision. RGB-D input, floor detection, scene encoding and phosphene rendering.
      <br><br><sub>Python · NumPy · OpenCV · PyTorch · Research</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/trader">Trader</a></h4>
      A trading research and execution bot. It runs a monthly ETF momentum rotation on Alpaca paper trading, with a live web dashboard and historical and prospective strategy comparisons.
      <br><br><sub>Python · FastAPI · Docker · Alpaca API</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/elden-ring-lore-network">The Architecture of Fate</a></h4>
      A network-science and NLP study of the Elden Ring world, with an interactive explorer that recomputes communities, centrality and TF-IDF keywords live in the browser.
      <br><br><sub>Python · Jupyter · NetworkX · Sigma.js · <a href="https://marwansummakieh.github.io/elden-ring-lore-network/">live explorer</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/envira-loss-experience">Envira Loss Experience</a></h4>
      An insurance loss-experience service that validates its CSV inputs at startup, reports loss ratios and claims by peril in DKK, and ships a portfolio review UI and an independent totals verifier.
      <br><br><sub>Python · FastAPI · Docker</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/MarwanSummakieh/portfolio-site">Portfolio site</a></h4>
      My personal site, with a devlog entry per project and an AI assistant that answers questions about my work.
      <br><br><sub>TypeScript · Next.js · Tailwind · <a href="https://marwansummakieh.me">marwansummakieh.me</a></sub>
    </td>
  </tr>
</table>

---

### All public projects

<!-- PROJECTS:START -->
| Project | What it is | Language | Last update |
| --- | --- | --- | --- |
| [helper-starter](https://github.com/MarwanSummakieh/helper-starter) | Starter: share your screen with a helper through a one-time code (Electron + WebRTC) | JavaScript | Dec 2026 |
| [media](https://github.com/MarwanSummakieh/media) | Media: educational self-hosted media server for a NAS (Python, FastAPI, SQLite, FFmpeg) with library scanning, direct play/remux/transcode to HLS, subtitles, live TV and watch history | Python | Dec 2026 |
| [pc1-windows](https://github.com/MarwanSummakieh/pc1-windows) | Earlier Windows-based PC1 attempt: unattended stripped Windows 11 install media, a C# host that runs as the shell, and an Electron controller UI | JavaScript | Dec 2026 |
| [pc1-controllers](https://github.com/MarwanSummakieh/pc1-controllers) | Python evdev/uinput input broker for PC1 that exclusively grabs physical gamepads and hands games a gated virtual controller | Python | Dec 2026 |
| [pc1-os](https://github.com/MarwanSummakieh/pc1-os) | PC1: a controller-only console OS on its own Yocto-built Linux image, with a Godot shell, Steam and Wine/Proton app support | GDScript | Dec 2026 |
| [pc1-shell](https://github.com/MarwanSummakieh/pc1-shell) | Godot 4 controller-first shell for PC1 (launcher, library, files, settings, on-screen keyboard) with an embedded Chromium browser built as a CEF GDExtension | GDScript | Dec 2026 |
| [pc1-services](https://github.com/MarwanSummakieh/pc1-services) | PC1 session daemons in Python: a PipeWire audio manager and a D-Bus notification server that keeps a persistent inbox for the shell | Python | Dec 2026 |
| [pc1-installers](https://github.com/MarwanSummakieh/pc1-installers) | Python worker that installs and launches Windows EXE/MSI apps in managed Wine/Proton prefixes for PC1, with a C bridge that makes setup wizards controller-friendly | Python | Dec 2026 |
| [portfolio-site](https://github.com/MarwanSummakieh/portfolio-site) · [live](https://marwansummakieh.me) | Source for my portfolio site: Next.js, TypeScript and Tailwind, with a project devlog and an AI chat assistant that answers questions about my work | TypeScript | Dec 2026 |
| [music](https://github.com/MarwanSummakieh/music) | Music: educational Spotify-style web player for YouTube Music, built on Node.js/Express with youtubei.js and yt-dlp, plus a PWA and a Kotlin Jetpack Compose Android client | HTML | Dec 2026 |
| [pc1-fdm](https://github.com/MarwanSummakieh/pc1-fdm) | Fork of Free Download Manager Classic (C++/MFC, HTTP and BitTorrent) adding a full-screen XInput controller UI so it runs as a PC1 app under Wine | C | Dec 2026 |
| [trader](https://github.com/MarwanSummakieh/trader) · [live](https://trader.marwansummakieh.me) | Python trading bot running a monthly ETF momentum rotation on Alpaca paper trading, plus a simulated crypto instance, with backtests, a FastAPI dashboard and Docker | HTML | Dec 2026 |
| [fyne-terminal](https://github.com/MarwanSummakieh/fyne-terminal) | Minimal GUI terminal emulator in Go that runs bash in a pseudo-terminal and renders its output in a Fyne window | Go | Dec 2026 |
| [elden-ring-lore-network](https://github.com/MarwanSummakieh/elden-ring-lore-network) · [live](https://marwansummakieh.github.io/elden-ring-lore-network/) | Network and NLP study of Elden Ring lore: a Python pipeline builds a graph from the Elden Ring Fan API, explored on an interactive Sigma.js site | Jupyter Notebook | Dec 2026 |
| [neural-network-from-scratch](https://github.com/MarwanSummakieh/neural-network-from-scratch) | Neural-network building blocks from scratch in Python and NumPy: neurons, dense layers, ReLU and softmax activations, and cross-entropy loss | Python | Dec 2026 |
| [storyroom](https://github.com/MarwanSummakieh/storyroom) | Realtime collaborative novel-writing workspace with shared TipTap editing, live cursors, scene chat and a story bible, built on Next.js, Yjs, Hocuspocus and Prisma | TypeScript | Dec 2026 |
| [prosthetic-vision-simulator](https://github.com/MarwanSummakieh/prosthetic-vision-simulator) | Master's thesis simulator for prosthetic vision: turns depth video into phosphene patterns, using RANSAC floor detection or a small PyTorch model to highlight walkable space | Python | Dec 2026 |
| [emergency-button](https://github.com/MarwanSummakieh/emergency-button) | Bachelor's project: React Native (Expo) app that sends your GPS location as an emergency alert, notifies nearby responders and shows danger zones on a map | TypeScript | Dec 2026 |
| [envira-rainfall-exposure](https://github.com/MarwanSummakieh/envira-rainfall-exposure) | Interview task: FastAPI service and CLI that finds a Danish asset's nearest weather station and reports its wet days and highest three-day rainfall | Python | Dec 2026 |
| [envira-loss-experience](https://github.com/MarwanSummakieh/envira-loss-experience) | Interview task: FastAPI service that reports insurance loss experience by peril (premium, incurred loss, loss ratio, claims) in DKK, with a review UI and Docker | Python | Dec 2026 |
| [neon-frontier](https://github.com/MarwanSummakieh/neon-frontier) | Neon Frontier: an original single-player RTS in Unity 6 with two factions, base building, power and supply economy, fog of war, aircraft and AI skirmishes | C# | Dec 2026 |
| [basketball-vr](https://github.com/MarwanSummakieh/basketball-vr) | Small Unity VR basketball scene for Oculus headsets built with the XR Interaction Toolkit: grab the ball and shoot at a hoop | C# | Dec 2026 |
| [murder-most-inconvenient](https://github.com/MarwanSummakieh/murder-most-inconvenient) | Unity 6 third-person murder-mystery prototype on a carnival train: gather clues and testimony, build theories in a notebook, then accuse a suspect | C# | Dec 2026 |
<!-- PROJECTS:END -->

### Languages across my repositories

<!-- LANGUAGES:START -->
```text
Python      ████████████████████  8 repos
C#          ████████░░░░░░░░░░░░  3 repos
TypeScript  ████████░░░░░░░░░░░░  3 repos
GDScript    █████░░░░░░░░░░░░░░░  2 repos
HTML        █████░░░░░░░░░░░░░░░  2 repos
JavaScript  █████░░░░░░░░░░░░░░░  2 repos
C           ███░░░░░░░░░░░░░░░░░  1 repo
Go          ███░░░░░░░░░░░░░░░░░  1 repo
```
<!-- LANGUAGES:END -->

<!-- UPDATED:START -->
<sub>23 public projects · updated automatically by GitHub Actions on 2026-12-27</sub>
<!-- UPDATED:END -->
