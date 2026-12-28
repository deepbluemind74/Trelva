# TRELVA

**Granular effect and looper plugin for Windows, macOS and Linux, by DeepBlueMind.** VST3, test version 1.0.20.

[![TRELVA, granular effect and looper plugin for Windows, macOS and Linux](img/share.jpg)](https://deepbluemind74.github.io/Trelva/)

### [Visit the website](https://deepbluemind74.github.io/Trelva/)

Trelva turns ordinary sounds into evolving textures, rhythmic echoes and atmospheric soundscapes.

## Features

- **11 effects with four variations each:** Spindle, Splice, Shards, Camber, Cadence, Prism, Veil, Cavern, Sparks, Grid and Flux, which makes 44 presets
- **Looper with two layers:** overdub, undo, quantize, reverse and variable speed
- **Hold sampler, tap tempo and bypass**
- **Reverb with four modes,** pitch modulation and a resonant low-pass filter
- **16 user presets and MIDI learn**
- **Tempo from your DAW** or set by hand

## Download and installation

| System | Download | Needs |
| :--- | :--- | :--- |
| **Windows** | [Trelva-Windows.zip](https://deepbluemind74.github.io/Trelva/Trelva-Windows.zip) | Windows 10 or 11, 64-bit |
| **macOS**, first test version | [Trelva-macOS.zip](https://deepbluemind74.github.io/Trelva/Trelva-macOS.zip) | macOS 11 (Apple Silicon) or 10.15 (Intel) |
| **Linux**, first test version | [Trelva-Linux.zip](https://deepbluemind74.github.io/Trelva/Trelva-Linux.zip) | 64-bit Intel or AMD, Ubuntu 22.04, Debian 12 or newer |

The macOS and Linux versions have passed automatic tests, but nobody has used them in a DAW yet. Please save your project before you try them.

**Windows:** Copy the folder `Trelva.vst3` to `C:\Program Files\Common Files\VST3`. To use Trelva without a DAW, start `Trelva.exe`. The files are not signed, so Windows may ask whether you trust them.

**macOS:** Copy `Trelva.vst3` to `~/Library/Audio/Plug-Ins/VST3`. macOS blocks the plugin at first, because Apple has not checked it. To allow it, paste this line into the program Terminal, then restart your DAW:

```
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Trelva.vst3
```

Logic and GarageBand cannot load VST3 plugins.

**Linux:** Copy the folder `Trelva.vst3` to `~/.vst3`.

Then let your DAW look for new plugins.

## Terms of use

Trelva is free to use, also for commercial music. Please share the link to the website instead of the files. By installing it, you agree to the [terms of use](terms.txt) (English and German).

## Manuals

Every ZIP contains all six manuals. You can also read them here:

| | English | Deutsch |
| :--- | :--- | :--- |
| First steps | [Quick Start](manuals/Trelva_Quick_Start_EN.pdf) | [Kurzanleitung](manuals/Trelva_Kurzanleitung_DE.pdf) |
| All functions | [User Manual](manuals/Trelva_User_Manual_EN.pdf) | [Bedienungsanleitung](manuals/Trelva_Bedienungsanleitung_DE.pdf) |
| Effects and knobs | [Effects](manuals/Trelva_Effects_EN.pdf) | [Effekte](manuals/Trelva_Effekte_DE.pdf) |

## Feedback

This is a test version, so unexpected behavior may occur. Please [open an issue](https://github.com/deepbluemind74/Trelva/issues) if you find a bug. It helps to mention:

- your DAW and your system: Windows, macOS (Apple Silicon or Intel) or Linux, with its version
- sample rate and buffer size
- the preset, and what you did before it happened

What has changed since version 1.0.12 is listed on the [website](https://deepbluemind74.github.io/Trelva/) under "What's new".

---

Independent project, not affiliated with any maker of effect pedals. VST is a registered trademark of Steinberg Media Technologies GmbH. [Licences of the website](licences.txt)
