# Synapse Kits Producer Web Tools

Documentation, browser compatibility, and local-first privacy notes for the free browser tools from [Synapse Kits](https://synapsekits.com). No account or sign-up is required.

## Free Browser Tools

| Tool | Purpose | Link |
| --- | --- | --- |
| **Sample Organizer** | Local-first drum kit & loop sorter with BPM/key detection | https://synapsekits.com/tools/sample-organizer |
| **Song Key & BPM Finder** | Detect musical key, Camelot notation, and BPM | https://synapsekits.com/tools/key-bpm-finder |
| **Stem Splitter & Vocal Remover** | Separate vocals, drums, bass, and other stems | https://synapsekits.com/tools/stem-splitter |
| **Tap Tempo BPM Counter** | Manual BPM measurement by tapping | https://synapsekits.com/tools/tap-tempo |
| **Camelot Wheel** | Interactive harmonic mixing reference | https://synapsekits.com/tools/camelot-wheel |

## Privacy Model (Local-First Architecture)

- **Sample Organizer** runs locally in your browser with **zero file uploads**. Audio files and sample folders stay on your machine and are analyzed client-side.
- No user accounts, logins, or cloud storage are required to use any of the 5 tools.

## Supported Browsers & Audio Formats

- **Sample Organizer:** Requires a Chromium-based browser with File System Access API support (**Google Chrome** or **Microsoft Edge** on desktop) to read and organize local sample folders.
- **Other Browser Tools (Key & BPM Finder, Stem Splitter, Tap Tempo, Camelot Wheel):** Supported in modern desktop browsers (Chrome, Edge, Firefox, Safari).
- **Audio Formats:** Standard uncompressed and compressed web audio formats supported by the browser Web Audio API (WAV, MP3, FLAC, OGG, M4A/AAC where supported by the OS/browser).

## Feedback & Issues

Report bugs or request tool improvements in [Issues](https://github.com/SynapseKits/producer-web-tools/issues) or email `cam@synapsekits.com`.
