# Obelisk

Drone generator instrument with a monolith on an empty plain as its interface: eight sound layers – core, sub, fifth, swarm, wind, choir, bells and shimmer – on up to 12 voices, 16 chords, five filter types, a motion LFO with chaos, and UNREST, DEPTH, SPACE and SURGE for living, breathing drones. Every layer is a glowing crack in the stone. 16 factory presets from MONOLITH to DROWNED BELL.

<img src="docs/screenshot.png" alt="Obelisk plugin window" width="720">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/obelisk/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 instrument support or the Standalone x64 executable (in DRONE mode Obelisk sounds without MIDI); Built with C++20 & JUCE.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/obelisk-vst/releases/tag/v0.1.0) (latest) | 2026-11-17 | [Obelisk-0.1.0-VST3.zip](https://github.com/niobiumface/obelisk-vst/releases/download/v0.1.0/Obelisk-0.1.0-VST3.zip) · [Obelisk-0.1.0-Standalone.exe](https://github.com/niobiumface/obelisk-vst/releases/download/v0.1.0/Obelisk-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/obelisk/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Obelisk-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Obelisk.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW and load Obelisk as an instrument.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
