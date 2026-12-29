# atlas-094-ignitionguitaramp

**Hot stack** · Shape a high-gain guitar amp and cabinet.

![Atlas 094 Hot stack CLAP editor with Gain, Low, Mid and Air controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sdeleon28/IgnitionGuitarAmp](https://github.com/sdeleon28/IgnitionGuitarAmp) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — THM Ignition guitar amp simulator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-094-ignitionguitaramp/releases) page:

- **Linux (`x86_64`)**: `atlas-094-ignitionguitaramp-linux-x86_64.clap.tar.gz` — extract `atlas-094-ignitionguitaramp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-094-ignitionguitaramp-macos-arm64.clap.tar.gz` — extract `atlas-094-ignitionguitaramp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=94 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_094_ignitionguitaramp.so` to `atlas-094-ignitionguitaramp.clap`.
On macOS, package `target/release/libatlas_094_ignitionguitaramp.dylib` into `atlas-094-ignitionguitaramp.clap/Contents/MacOS/atlas-094-ignitionguitaramp`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
