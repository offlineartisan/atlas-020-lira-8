# atlas-020-lira-8

**Eight reeds** · Cross-modulate eight oscillators for beating drones.

![Atlas 020 Eight reeds CLAP editor with Spread, Coupling, Drones and Tremolo controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [MikeMorenoDSP/LIRA-8](https://github.com/MikeMorenoDSP/LIRA-8) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Virtual Lyra-8 chaotic drone/FM synthesizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-020-lira-8/releases) page:

- **Linux (`x86_64`)**: `atlas-020-lira-8-linux-x86_64.clap.tar.gz` — extract `atlas-020-lira-8.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-020-lira-8-macos-arm64.clap.tar.gz` — extract `atlas-020-lira-8.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=20 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_020_lira_8.so` to `atlas-020-lira-8.clap`.
On macOS, package `target/release/libatlas_020_lira_8.dylib` into `atlas-020-lira-8.clap/Contents/MacOS/atlas-020-lira-8`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
