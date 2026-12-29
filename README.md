# atlas-026-wavetable

**Double scan** · Crossfade two scanning wavetable oscillators.

![Atlas 026 Double scan Scandinavian Portable CLAP editor with Balance, Detune, Warp and Cutoff controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [FigBug/Wavetable](https://github.com/FigBug/Wavetable) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — SocaLabs 2-oscillator wavetable synth with custom WAV loading

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-026-wavetable/releases) page:

- **Linux (`x86_64`)**: `atlas-026-wavetable-linux-x86_64.clap.tar.gz` — extract `atlas-026-wavetable.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-026-wavetable-macos-arm64.clap.tar.gz` — extract `atlas-026-wavetable.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
