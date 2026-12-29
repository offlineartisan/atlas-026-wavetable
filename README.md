# atlas-026-wavetable

**Double scan** · Crossfade two scanning wavetable oscillators.

![Atlas 026 Double scan CLAP editor with Balance, Detune, Warp and Cutoff controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [FigBug/Wavetable](https://github.com/FigBug/Wavetable) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — SocaLabs 2-oscillator wavetable synth with custom WAV loading

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-026-wavetable/releases) page:

- **Linux (`x86_64`)**: `atlas-026-wavetable-linux-x86_64.clap.tar.gz` — extract `atlas-026-wavetable.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-026-wavetable-macos-arm64.clap.tar.gz` — extract `atlas-026-wavetable.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=26 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_026_wavetable.so` to `atlas-026-wavetable.clap`.
On macOS, package `target/release/libatlas_026_wavetable.dylib` into `atlas-026-wavetable.clap/Contents/MacOS/atlas-026-wavetable`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
