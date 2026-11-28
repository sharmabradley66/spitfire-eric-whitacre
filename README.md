<h1 align="center">Spitfire Eric Whitacre - Choral Sample Library Host on Windows 10/11</h1>

<p align="center"><i>Spitfire Eric Whitacre runs the Eric Whitacre choral library inside a Windows DAW, exposing articulation switching, microphone mixing, and a standalone CLI for batch preset rendering. This page documents requirements, configuration paths, engine behavior, shortcuts, and CLI flags for producers, composers, and studio admins.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Eric Whitacre on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sharmabradley66.github.io/spitfire-eric-whitacre/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Spitfire Eric Whitacre is a Windows instrument plug-in and host utility for the Eric Whitacre choral sample library. It streams articulations from disk, mixes close and ambient microphone positions, and exposes the same engine through a GUI and a headless CLI.

### What It Does

Loads the Eric Whitacre choir patches as VST3 or standalone instruments, maps keyswitches to vowel and syllable articulations, and blends up to four microphone positions with independent gain, pan, and stereo width.

### Who It Is For

Composers scoring choral passages, producers layering sustained pads, and studio admins provisioning sample-library templates across shared Windows workstations. No external sampler is required.

### What Ships in the Build

The VST3 plug-in, a standalone player executable, the `sfew-cli` helper binary, default articulation maps, and factory microphone presets. Sample content is referenced from the library install path, not bundled.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, SSE4.2 | 8-core x64, AVX2 |
| RAM | 8 GB | 16 GB or more |
| Display | 1280x720, 100% scaling | 1920x1080, GPU-accelerated |
| Storage | 40 GB for library on SSD | 80 GB NVMe for library plus cache |
| Host | VST3 host, 48 kHz | VST3 host, 48/96 kHz, ASIO driver |

## Key Features

* **Articulation Keyswitching**, maps vowel and syllable phrases to MIDI notes and velocity layers.
* **Microphone Mixer**, blends close, tree, ambient, and outrigger positions with per-mic gain and pan.
* **Disk Streaming**, loads samples on demand with a configurable preload buffer.
* **Temp Sync**, locks choral phrases to host tempo for sustained and staccato transitions.
* **Preset Tree**, stores articulation and mic combinations as recallable presets.
* **Headless Renderer**, renders presets to WAV through `sfew-cli` without a DAW.
* **MIDI Learn**, binds CC messages to mic gain, expression, and articulation select.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\SpitfireAudio\EricWhitacre\settings.json` | Global engine and audio settings |
| `%APPDATA%\SpitfireAudio\EricWhitacre\presets\` | User presets and mic mixes |
| `%LOCALAPPDATA%\SpitfireAudio\EricWhitacre\cache\` | Streamed sample cache and indexes |
| `%LOCALAPPDATA%\SpitfireAudio\EricWhitacre\logs\` | Runtime and render logs |
| `%PROGRAMDATA%\SpitfireAudio\EricWhitacre\library.json` | Shared library path and version manifest |
| `%PROGRAMDATA%\SpitfireAudio\EricWhitacre\licenses\` | Machine-level license records |

| Setting | Default | Notes |
|---------|---------|-------|
| `audio.sampleRate` | `48000` | 44100/48000/96000; must match host |
| `engine.preloadBufferMB` | `512` | Raise to reduce disk streaming stalls |
| `engine.streamingMode` | `adaptive` | `adaptive`, `memory`, or `disk` |
| `mic.defaultPositions` | `close,tree` | Comma list of enabled positions |
| `updates.channel` | `stable` | `stable` or `beta` |
| `telemetry.enabled` | `true` | Anonymous usage stats only |
| `log.level` | `info` | `error`, `warn`, `info`, `debug` |

## Engine Comparison

| Mode | Preload RAM | Disk Read | Latency | When to pick |
|------|-------------|-----------|---------|--------------|
| Adaptive | ~512 MB | Low | ~3 ms | Default for most projects |
| Memory | ~4 GB | None after load | ~1 ms | Small sessions, max responsiveness |
| Disk | ~64 MB | High | ~8 ms | Low-RAM machines, large templates |
| Render (CLI) | Configurable | High | N/A | Offline batch rendering |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open mic mixer | `Ctrl+M` |
| Toggle all mics bypass | `Ctrl+Shift+M` |
| Previous articulation | `Ctrl+Left` |
| Next articulation | `Ctrl+Right` |
| Save preset | `Ctrl+S` |
| Load preset browser | `Ctrl+P` |
| Panic / all notes off | `Ctrl+.` |
| Toggle tempo sync | `Ctrl+T` |
| Copy settings to clipboard | `Ctrl+Shift+C` |
| Open log folder | `Ctrl+Shift+L` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--library` | path | Override library install directory |
| `--preset` | name | Load a named preset before render |
| `--render` | path | Render loaded preset to WAV file |
| `--mic` | list | Comma-separated microphone positions |
| `--samplerate` | hz | Set output sample rate |
| `--buffer` | mb | Set preload buffer size in MB |
| `--log-level` | level | Set verbosity: error, warn, info, debug |
| `--no-telemetry` | none | Disable telemetry for this run |

```bash
sfew-cli --preset "Choir_Sustained_Ah" --mic close,tree --samplerate 48000 --render out.wav
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Success |
| `2` | Library path or manifest not found |
| `3` | Preset missing or invalid |
| `4` | Render failed (disk, audio device) |
| `5` | License validation failed |

## Troubleshooting

### Plug-in missing from DAW scan

Host does not list the VST3 after install, usually due to a scan path mismatch.

1. Confirm `EricWhitacre.vst3` exists in `C:\Program Files\Common Files\VST3`.
2. Add that folder to the host's VST3 scan path explicitly.
3. Rescan the plug-in database, then restart the host.
4. Verify `library.json` in `%PROGRAMDATA%` points to a valid sample folder.

### Samples cut off on note attack

Phrases truncate at onset, often from an undersized preload buffer or slow disk.

1. Raise `engine.preloadBufferMB` to `1024` in `settings.json`.
2. Switch `engine.streamingMode` to `adaptive` or `memory`.
3. Move the library off a network share to local SSD.
4. Confirm the drive is not throttled during large patch loads.

### Render produces silent WAV

`sfew-cli` completes with no audio content, typically a mic or preset mismatch.

1. Check the exit code; `3` means the preset name was wrong.
2. Pass `--mic` with positions enabled in the loaded preset.
3. Confirm `--render` path is writable and not a protected folder.
4. Re-run with `--log-level debug` and inspect logs in `%LOCALAPPDATA%`.

### High DPI UI renders blurry

Scaling artifacts at 150% or higher display scaling on Windows 11.

1. Right-click the plug-in's standalone EXE and open Properties.
2. Under Compatibility, click Change high DPI settings.
3. Enable the override and select System (Enhanced).
4. Restart the host or standalone player.

## FAQ

### Can I share mic-mix presets between two Windows machines?

Yes. Copy the `presets` folder from `%APPDATA%\SpitfireAudio\EricWhitacre\` on the source machine to the same path on the target. The library manifest still resolves samples from each machine's `library.json`.

### Does the engine respect host tempo automation for choral phrases?

It does when `Ctrl+T` tempo sync is enabled and the host sends valid tempo changes. Offline CLI renders use a fixed tempo passed through the preset unless overridden.

### Who receives the anonymous telemetry data?

Only aggregate usage counters (patch loads, feature toggles) are sent, with no MIDI or audio content. Disable it permanently in `settings.json` via `telemetry.enabled` or per run with `--no-telemetry`.

## Notes

Eric Whitacre and Spitfire Audio are trademarks of their respective owners. Sample content and libraries are licensed separately from this plug-in. Engine behavior and available articulations depend on the installed library version.