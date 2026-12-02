# ROB‑RUN‑Overlay

**Author:** IntersectScholar

A lightweight overlay for **ROB RUN** that displays live statistics, timers, and custom alerts. Perfect for streamers and casual players who want on‑screen information without leaving the game.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

ROB‑RUN‑Overlay is an open‑source companion that draws a transparent layer over the game window. It reads game data in real time and renders it as readable text or icons, helping you keep track of:

- Current score and rank
- Lap and segment timers
- Personal bests and records
- Custom alerts (e.g., “New high‑score!”)

The project is built with performance in mind, keeping CPU and memory usage minimal so it never interferes with gameplay.

---

## Features

| Feature | Description |
|---------|-------------|
| **Live stats** | Real‑time display of score, rank, and lap times. |
| **Timer overlays** | Countdown and elapsed timers for each segment. |
| **Custom alerts** | User‑defined messages and sound cues. |
| **Theme support** | Light and dark visual themes; easy to add more. |
| **Streamer‑ready** | Transparent background works with OBS, XSplit, and similar capture tools. |
| **Cross‑platform** | Runs on Windows 10+ and modern Linux distributions. |
| **Open source** | Fully transparent code; contributions welcomed. |

---

## Installation

1. Click the **Download** button below to open the setup page.
2. Follow the on‑screen instructions to install the overlay.

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge&logo=github" alt="Download"></a>
</div>

*The installer will place the program in a dedicated folder and create a desktop shortcut.*

---

## Usage

1. Launch **ROB‑RUN**.
2. Start **ROB‑RUN‑Overlay** from the desktop shortcut or start menu.
3. The overlay appears automatically on top of the game window.
4. Use the tray icon (bottom‑right) to pause, reload configuration, or exit.

**Tip for streamers:** Enable “Capture layered windows” in your streaming software to ensure the overlay is visible to viewers.

---

## Contributing

Contributions are encouraged! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

See `CONTRIBUTING.md` for detailed guidelines and coding style preferences.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for full details.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```