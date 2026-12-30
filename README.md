# Runs Assistant

[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)

Runs Assistant is a free, open-source MIDI "middleware" plug-in (VST3 / CLAP /
AU) for DAWs. Play **two notes together** to fire a realistic scale **run**
between them - shaped in time (S-curve) and accented to the beat, over a chosen
number of host beats.

Insert it before a virtual instrument: it makes no sound of its own, consumes
the trigger pair, and passes everything else straight through.

> Discussion, feedback and user demos: [Runs Assistant on VI-Control](https://vi-control.net/community/threads/latest-release-0-1-3-2026-oct-09-runs-assistant-free-plugin.175704/).

![Runs Assistant plug-in UI](docs/media/ui.png)

## Features

- Trigger a run by playing two notes together; engine Off / Up / Down
- 16 scale modes plus a custom 12-pitch-class map
- Density in notes per beat (1..16) or Tuplets ratio mode (e.g. 7 notes over
  4 beats = 7:4)
- S-curve timing, beat-accented velocities, swell/taper arc, note overlap toggle
- Fold and zig-zag pitch walks across the span
- Seeded velocity and timing humanize
- MIDI CC / note / program-change remote control with GUI mirroring
- Drag-to-DAW MIDI export and whole-state copy/paste as JSON
- VST3, CLAP and Audio Unit (`aumf` + `aumi` MIDI FX), plus a dev Standalone
- Headless CTest suite: core vectors, processor conformance, randomized invariants

## Demos and screenshots

[![Watch the Runs Assistant quick demo on YouTube](docs/media/video-demo.jpg)](https://www.youtube.com/watch?v=ZLnuUFAS-_o)

*[Runs Assistant (Beta) Quick Demo](https://www.youtube.com/watch?v=ZLnuUFAS-_o) on YouTube.*

**Audio demos**

| Demo | Length | What it shows |
|---|---|---|
| [Dimension strings](docs/media/demo-dimension-strings.mp3) | 42 s | Octatonic half-whole scale with a slow S-curve, dimension strings |
| [VWinds flute](docs/media/demo-vwinds-flute.mp3) | 18 s | CC87 direction and CC88 beat count driving a run on a VWinds flute |

**Screenshots**

![Runs Assistant plug-in UI](docs/media/ui.png)

*Plug-in panel: scale grid, Beats, Density, Curve, Accent, Arc, Walk, Overlap, curve preview, MIDI export and Copy/Paste.*

![Runs Assistant generated run in the DAW piano roll](docs/media/daw-piano-roll.png)

*Generated run and CC automation lanes in the DAW piano roll.*

![Earlier Runs Assistant development UI](docs/media/ui-early.webp)

*Earlier development UI preview.*

More demos and discussion are in the [VI-Control release thread](https://vi-control.net/community/threads/latest-release-0-1-3-2026-oct-09-runs-assistant-free-plugin.175704/).

## Download and install

Release zips are produced by `tools/make-release.ps1` (Windows) and the
`mac.yml` GitHub Actions workflow (macOS universal) and published on the
[Releases](https://github.com/sinefold/runsassistant/releases) page when
available (current version: 1.0.0). Each zip contains the plug-in bundles,
`UserManual.html`, `RELEASE_NOTES.md`, `README.md`, `LICENSE` and
`THIRD_PARTY_NOTICES.md`.

- **Windows:** copy `Runs Assistant.vst3` into
  `C:\Program Files\Common Files\VST3\` and/or `Runs Assistant.clap` into
  `%LOCALAPPDATA%\Programs\Common\CLAP\`.
- **macOS:** copy `Runs Assistant.vst3` into `/Library/Audio/Plug-Ins/VST3/`,
  `Runs Assistant.clap` into `~/Library/Audio/Plug-Ins/CLAP/`, and the
  `.component` bundles into `/Library/Audio/Plug-Ins/Components/`.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for install details, macOS quarantine
and AU cache notes, and known issues. The full user guide is
[docs/UserManual.html](docs/UserManual.html).

## Requirements

- Primary validation host: REAPER 7.x on Windows (VST3 + CLAP).
- macOS builds (universal, arm64 + x86_64) are CI-produced; other hosts are
  best-effort.
- No installer and no preset files in v1: use Copy/Paste for settings.

## Build from source

Stack: JUCE 8.0.15, C++17, CMake 3.27+. Dependencies are pinned git submodules
(`libs/JUCE` tag 8.0.15, `libs/clap-juce-extensions`).

Windows: Visual Studio 2022/2026 with C++ workload + Windows SDK.
CMake 3.27+. First configure needs network (JUCE pulls the VST3 SDK).

```pwsh
git submodule update --init --recursive --depth 1
cmake --preset win-x64
cmake --build --preset win-x64
ctest --test-dir build/win-x64 -C Release --output-on-failure
```

macOS universal build: run the manual `Mac Build (manual)` workflow
(`.github/workflows/mac.yml`).

Binaries land under `build/win-x64/RunsAssistant_artefacts/Release/`
(`VST3/`, `CLAP/`, `Standalone/` subfolders). `RUNS_ENABLE_CLAP=OFF`
skips the CLAP wrapper.

### Tests

Four headless CTest suites: `P0StateRoundTrip` (chunk I/O), `CoreTests`
(JUCE-free engine vectors + sweeps), `ProcessorTests` (real-processBlock
conformance: pair matrix, epsilon alignment, cut matrix, CC mapping, chunk
round-trip, engine-switch chain regressions) and `InvariantsTests` (52
randomized long sessions against the real `processBlock` with a stub
playhead; deterministic splitmix64 seeds; asserts byte-level stream
invariants per specification.md S5/S10 incl. engine-off passthrough, run
pitch/timing/velocity integrity, note-off gating at gate_fraction x gap,
cut/counter consistency and engine-state chains). Run with:

```pwsh
ctest --test-dir build/win-x64 -C Release --output-on-failure
```

The whole suite stays under a second; `InvariantsTests` prints the session
seed plus a per-sample event dump on any failure so a run can be replayed.

### Deploy to REAPER (dev loop)

Building does NOT deploy: close REAPER first (a loaded plug-in locks its
binary), then:

```pwsh
pwsh tools/deploy.ps1
```

which copies the fresh CLAP into `%LOCALAPPDATA%\Programs\Common\CLAP\`
and merges the VST3 bundle into `%COMMONPROGRAMFILES%\VST3\`.

### Release packaging

```pwsh
pwsh tools/make-release.ps1
```

packs `out\RunsAssistant-<version>-win-x64.zip` (VST3 + CLAP + docs + SHA256).
CI (`.github/workflows/ci.yml`) builds all formats, runs CTest, and gates the
VST3/CLAP through pluginval strictness 7.

### Debug playhead log

The debug overlay (bottom-right toggle) shows the current playhead read
(beat / bpm) and engine state. To capture a per-block CSV log in REAPER,
set an environment variable before starting REAPER:

```pwsh
$env:RUNSASSISTANT_SPIKE_LOG = "C:\temp\runs-spike.csv"
```

## Documentation

- [specification.md](specification.md) - normative behavioural specification.
- [plan.md](plan.md) - phased build order and project conventions.
- [AGENTS.md](AGENTS.md) - development guide (build / test / deploy loop).
- [docs/UserManual.html](docs/UserManual.html) - end-user manual.

## License

Copyright (C) 2026 sinefold.

Runs Assistant is free software: you can redistribute it and/or modify it under
the terms of the GNU Affero General Public License as published by the Free
Software Foundation, version 3 of the License. See [LICENSE](LICENSE) for the
full text.

Third-party components (JUCE, VST 3 SDK, clap-juce-extensions, CLAP,
clap-helpers) and their licenses are listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Source code and issue tracker: https://github.com/sinefold/runsassistant
