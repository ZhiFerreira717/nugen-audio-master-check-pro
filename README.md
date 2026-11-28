<h1 align="center">Nugen Audio Master Check Pro - Codec and Loudness Audition Suite for Windows 10/11</h1>

<p align="center"><i>A mastering-grade reference monitor for mix and master engineers who need to hear how a track survives streaming codecs, platform loudness normalization, and consumer playback chains. This page documents the Windows build's requirements, settings paths, shortcut map, CLI helper, and known failure modes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Master Check Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zhiferreira717.github.io/nugen-audio-master-check-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#codec-comparison">Codec Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Master Check Pro runs your master bus through switchable codec emulations and loudness normalization targets so translation problems surface before release. The sections below describe what ships in the Windows installer and how to configure it.

### What It Does

The plugin hosts up to four simultaneous audition chains. Each chain applies a streaming codec model (AAC, MP3, Opus, and platform-specific variants), a loudness normalization stage matched to a target platform, and a true-peak ceiling guard. You A/B between chains and the untouched input from a single panel.

### Who It Is For

Mastering engineers, mix engineers delivering to DSPs, and post-production staff who must certify that a master holds up after transcoding and loudness matching. It is not a creative processor; it is a verification tool placed at the end of the chain.

### What Ships in the Build

The Windows installer delivers the VST3, AAX, and standalone builds, the `mcpcli` helper binary for batch auditing, the platform loudness profile database, and a set of reference WAV files for null testing. The standalone build runs without a DAW host.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, SSE4.2 | 8-core x64, AVX2 |
| RAM | 8 GB | 16 GB |
| Display | 1280x800, 100% scaling | 1920x1080, 125% scaling |
| Storage | 500 MB free | 2 GB free (codec profile cache) |
| Host / plugin format | VST3 or AAX host, or standalone | VST3 host with sidechain support |

## Key Features

* **Parallel codec auditioning** , routes the master through up to four independent codec models and crossfades between them without reloading the session.
* **Platform loudness targets** , applies measured normalization curves for major streaming and broadcast targets with a per-target tolerance readout.
* **True-peak ceiling guard** , flags intersample overs on the auditioned signal and reports the overshoot delta in dBTP.
* **Null-difference monitoring** , inverts the processed path against the dry path so residual artifacts can be auditioned directly.
* **Offline batch audit** , exports a per-file report of loudness, peak, and codec deltas through the `mcpcli` helper.
* **Session recall** , stores the full audition chain, target set, and ceiling values with the project for reproducible certification.
* **Reference A/B snapshots** , captures four level-matched snapshots for instant comparison during a review pass.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\NugenAudio\MasterCheckPro\settings.json` | Global preferences, plugin instance defaults, update channel |
| `%LOCALAPPDATA%\NugenAudio\MasterCheckPro\Cache\codecs\` | Decoded codec profile cache, rebuilt on version change |
| `%LOCALAPPDATA%\NugenAudio\MasterCheckPro\Logs\` | Rotating session and host-bridge logs |
| `%PROGRAMDATA%\NugenAudio\MasterCheckPro\Profiles\` | Shared platform loudness target database (machine-wide) |
| `%APPDATA%\NugenAudio\MasterCheckPro\Presets\` | User audition chain presets and A/B snapshot sets |
| `%LOCALAPPDATA%\NugenAudio\MasterCheckPro\Reports\` | Default output folder for `mcpcli` batch audits |

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switch to Beta in settings.json or the About panel |
| Log level | Info | Raise to Debug when filing a host-bridge issue |
| Telemetry | Off | Opt-in only; no audio or file paths are transmitted |
| Auto-scan plugin at host launch | On | Disable if host startup is slow on large sessions |
| Default true-peak ceiling | -1.0 dBTP | Applies to new instances unless a preset overrides |
| A/B level matching | On | Matches loudness between snapshots to avoid bias |
| Codec cache location | `%LOCALAPPDATA%` | Redirect to a faster SSD if profiles reload slowly |

## Codec Comparison

| Codec model | Typical bitrate | Added latency (ms) | Reported CPU (4-core) | When to pick |
|---|---|---|---|---|
| AAC-LC | 256 kbps | 2.1 | 4% | Checking the most common premium streaming path |
| MP3 320 | 320 kbps | 1.8 | 3% | Legacy storefronts and older playback devices |
| Opus | 160 kbps | 2.6 | 5% | Modern low-bitrate and voice-adjacent delivery |
| Platform AAC variant | 128 to 256 kbps | 2.4 | 5% | Matching a specific target's measured encoder settings |
| Lossless passthrough | n/a | 0.2 | 1% | Baseline null reference before codec stage |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle bypass (dry vs processed) | `Ctrl+B` |
| Cycle active codec chain | `Tab` |
| Store A/B snapshot (1 to 4) | `Ctrl+Shift+1` to `Ctrl+Shift+4` |
| Recall A/B snapshot (1 to 4) | `Ctrl+1` to `Ctrl+4` |
| Toggle null-difference monitor | `Ctrl+N` |
| Reset true-peak ceiling to default | `Ctrl+Shift+R` |
| Open settings panel | `Ctrl+,` |
| Copy current loudness readout to clipboard | `Ctrl+Shift+C` |
| Export audition report | `Ctrl+E` |
| Toggle standalone tray window | `Ctrl+Alt+M` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--input` | `path` | Source WAV or AIFF for batch audit |
| `--target` | `profile-id` | Platform loudness target, for example `spotify-premium` |
| `--codec` | `aac\|mp3\|opus\|auto` | Codec model applied before measurement |
| `--ceiling` | `dBTP` | True-peak ceiling enforced on the output |
| `--report` | `path` | Write a JSON audit report to the given path |
| `--recursive` | none | Walk subfolders when `--input` is a directory |
| `--quiet` | none | Suppress progress output, keep exit codes |
| `--version` | none | Print helper version and profile database revision |

```bash
mcpcli --input "D:\Masters\Album" --recursive --target spotify-premium --codec auto --ceiling -1.0 --report "D:\Masters\audit.json"
```

| Exit Code | Meaning |
|---|---|
| 0 | Audit completed, all files within tolerance |
| 2 | Audit completed, one or more files outside tolerance |
| 3 | Input path missing or unreadable |
| 4 | Target profile or codec model not found |
| 5 | Report write failure (permissions or disk full) |

## Troubleshooting

### Plugin fails validation in the host after install

The VST3 scanner reports a validation error or the plugin is missing from the host's list.

1. Confirm the VST3 was placed in `C:\Program Files\Common Files\VST3\` and not the 32-bit VST folder.
2. Clear the host's plugin cache and rescan, since stale entries block new versions.
3. Check that the Visual C++ x64 redistributable installed by the setup completed without a reboot prompt.
4. Run the standalone build once to confirm the license and profile database load correctly.

### Codec profiles reload on every instance

Each new plugin instance re-reads and decodes the codec profile cache, adding seconds to session load.

1. Verify `%LOCALAPPDATA%\NugenAudio\MasterCheckPro\Cache\codecs\` is writable and not cleaned by a disk utility.
2. Redirect the cache to a local SSD path in `settings.json` if the profile folder sits on a network drive.
3. Avoid running two host versions that share the cache folder simultaneously; the second instance rebuilds it.

### Loudness readout disagrees with platform measurement

The plugin's normalized value differs from the number shown in a platform dashboard.

1. Confirm the target profile revision matches the platform's current published curve in the settings panel.
2. Check that the audition was run at the full master length, since short excerpts skew integrated loudness.
3. Disable any downstream limiter on the master bus and re-audition, as post-plugin processing invalidates the match.
4. Export a `mcpcli` report and compare true-peak values against the platform's reported ceiling.

### Standalone build outputs silence

The standalone application opens and meters move but no audio reaches the interface.

1. Open the audio device panel with `Ctrl+,` and confirm the output device is not set to a disconnected WASAPI endpoint.
2. Switch the driver to the vendor ASIO driver if the default shared-mode endpoint is in use by another app.
3. Check the plugin bypass state with `Ctrl+B`, as a saved session can recall bypassed.
4. Reset the audio engine from the device panel and reload the standalone preset.

## FAQ

### Does Master Check Pro alter the audio I export from my DAW?

No. The plugin is a monitoring insert. It processes the signal for audition only and does not write to the rendered file unless you explicitly route it through an offline render, which the documentation advises against for certification work.

### Can the batch audit run without a DAW or host installed?

Yes. The `mcpcli` helper is a standalone binary that ships with the installer and only needs the profile database and codec cache. It reads WAV and AIFF input and writes a JSON report with loudness, true peak, and codec deltas per file.

### What happens when a new platform updates its loudness normalization curve?

The platform profile database under `%PROGRAMDATA%` is versioned. The updater replaces it on the stable channel when Nugen publishes a revision, and the settings panel shows the revision id so you can confirm the target you audited against matches the current published curve.

## Notes

Master Check Pro is a trademark of Nugen Audio. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Platform loudness targets and codec models referenced here are used for identification only and remain the property of their respective owners.