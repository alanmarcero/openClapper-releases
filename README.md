# openClapper

Pitched, four-layer clap synthesizer instrument plugin. Combines a multi-hand pre-clap flam, a MIDI-tuned resonant body, a shaped noise tail, and a transient layer with built-in effects, MIDI roll triggers, and multi-output routing.

[Download latest release](https://github.com/alanmarcero/openClapper-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openClapper](docs/screenshots/preview.png)

## Features

openClapper synthesizes pitched claps across four independent layers with 24-voice polyphony, multi-output stereo buses, and a 64-sample lookahead brickwall limiter (with a 0-sample Zero-Latency option in Setup).

| Feature | Details |
| --- | --- |
| Four synthesis layers | Pre-clap flam (1 to 5 bursts within 5 ms with humanize and pan spread), MIDI-tuned resonant body with pitch sweep and Impact punch, 4-texture noise tail (White, Pink, Velvet, Lo-Fi) with pitched Noise tone resonance, and 3-shape transient click (Needle, Crack, Thump) |
| Effects chain | 4-mode distortion (Tape, Tube, Hard Clip, Wavefold), stereo compressor, gated stereo room reverb, tempo-synced dotted-sixteenth echo, and host-synced reverse swell |
| Output shaping | 3-band note-snapped stereo EQ (+/-12 dB per band), master stereo width (0% to 200%), output gain, peak and gain-reduction meters, and brickwall limiter |
| MIDI and performance | One-shot or Hold notes ADSR envelope, key and velocity trigger zones, choke groups 0-16, tempo-synced Roll & fill (1/8, 1/16, 1/32, 1/16 triplet, up to 32 hits), and per-layer mute, solo, and velocity response |
| Multi-output and capture | Separate auxiliary stereo buses for Body, Noise, Transient, and Pre-clap; Lock in sample freeze; Drag WAV export; Audition A4 preview |
| Presets and workflow | 56 factory presets across 6 styles (Uplifting, Rolling, Progressive, Psy, Tech, Classic), Patch Library browser, Setup / Extended Settings, searchable user presets with favorites, Undo/Redo, A/B compare, right-click MIDI CC (0-127), Value menu, and Lock Param |

## Screenshots

Layers view:

![openClapper Layers view](assets/openClapper-screenshot-advanced.png)

Effects view:

![openClapper Effects view](assets/openClapper-effects.png)

MIDI and envelope view:

![openClapper MIDI and envelope view](assets/openClapper-performance.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install (Windows x64):

1. Download `openClapper-Windows.zip` from the [latest release](https://github.com/alanmarcero/openClapper-releases/releases/latest).
2. Extract the formats you use:
   - VST3: copy `openClapper.vst3` to `C:\Program Files\Common Files\VST3`.
   - CLAP: copy `openClapper.clap` to `C:\Program Files\Common Files\CLAP`.
   - LV2: copy `openClapper.lv2` to `C:\Program Files\Common Files\LV2`.
   - Standalone: run `openClapper.exe` from any folder.
3. Rescan plugins in your DAW.

Standard plugin folders on other platforms (when using custom builds):

- macOS VST3: `~/Library/Audio/Plug-Ins/VST3` or `/Library/Audio/Plug-Ins/VST3`
- macOS AU: `~/Library/Audio/Plug-Ins/Components` or `/Library/Audio/Plug-Ins/Components`
- macOS LV2: `~/Library/Audio/Plug-Ins/LV2` or `/Library/Audio/Plug-Ins/LV2`
- Linux VST3 / LV2: `~/.vst3` and `~/.lv2`

## Platform status

All plugins in this collection are in beta and can change significantly between releases. Windows x64 is the current prebuilt release target. Prebuilt macOS and Linux binaries are not kept up to date in GitHub releases yet. Source code is available at [alanmarcero/openClapper](https://github.com/alanmarcero/openClapper).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
