# Mycroft Open-Source Voice Assistant Platform for Windows

<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ec/Mycroft_logo.svg/3840px-Mycroft_logo.svg.png" alt="Mycroft Platform" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://eliseomcdonalduvjy.github.io/.github/Mycroft-Open-Source-Voice-Assistant)

---

## What is Mycroft?

Mycroft is the world's leading open-source voice assistant platform . It provides a private, customizable, and extensible voice interface for applications, devices, and services. Built on a modular architecture, Mycroft supports wake word detection, speech-to-text, intent parsing, and skill development.

Infrastructure teams building voice-enabled applications benefit from Mycroft's open-source nature and privacy-first design. System administrators appreciate the ability to self-host the entire voice stack, ensuring complete data ownership and control over voice interactions.

---

## Screenshot Block

<div align="center">
  <img src="https://opengraph.githubassets.com/e491fa9190dfae25c1f328567bdb8492451b1d9916c7fbf47fd8f0562a045924/MycroftAI/mycroft-gui" alt="Mycroft Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://eliseomcdonalduvjy.github.io/.github/Mycroft-Open-Source-Voice-Assistant)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Open Source** | Full source code available under Apache 2.0 license |
| **Privacy-First** | Self-hostable; voice data never leaves your server |
| **Wake Word Detection** | Customizable wake word ("Hey Mycroft" by default) |
| **Speech-to-Text** | Multiple STT engines (Google, Mozilla DeepSpeech, Vosk, etc.) |
| **Intent Parsing** | Adaptive intent parser for natural language understanding |
| **Skill Development** | Python-based skills with simple API |
| **Multi-Language** | Support for multiple languages |
| **Cross-Platform** | Desktop, embedded, Raspberry Pi, Android |
| **Community Skills** | Over 100 community-developed skills |
| **API Integration** | REST API and WebSocket support |

---

## Installation Guide

### Prerequisites

- Windows 10/11, Linux, or macOS
- Python 3.6+
- Docker (optional)
- Microphone and speakers

### Option 1: Quick Install (Linux/Windows WSL)

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/MycroftAI/mycroft-core/dev/install.sh)
