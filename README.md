# AliceInCradle‑X‑DGLAB‑Tracker
**Author:** futurewolfline

A lightweight companion for AliceInCradle that tracks DGLAB sessions, providing real‑time statistics and simple on‑screen overlays.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview
AliceInCradle‑X‑DGLAB‑Tracker captures data from DGLAB sessions and presents it instantly, helping players monitor performance without leaving the game. It is built with minimal dependencies, making it easy to integrate into existing setups.

---

## Features
- **Real‑time stats** – Heart rate, brainwave levels, and session duration displayed live.
- **Overlay support** – Simple on‑screen display that can be toggled on/off.
- **Low footprint** – Designed to run smoothly alongside the game.
- **Cross‑platform** – Works on Windows and Linux (via Wine).
- **Open source** – Fully transparent code, free to modify and redistribute.

---

## Installation
1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue" alt="Download"></a>
2. Extract the archive to a folder of your choice.
3. Ensure that the DGLAB driver is installed and the game is running.

---

## Usage
1. Launch `AliceInCradle-X-DGLAB-Tracker.exe` (or the appropriate binary for your OS).
2. The overlay will appear automatically once a DGLAB session starts.
3. Press **F9** to toggle the overlay visibility.
4. Press **F10** to open the configuration window.

---

## Contributing
Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please adhere to the existing code style and include tests where appropriate.

---

## License
This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```