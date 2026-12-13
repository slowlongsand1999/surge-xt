<h1 align="center">Surge Xt - Hybrid Wavetable and FM Synthesizer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2b8a3e?style=flat&labelColor=161b22" alt="Release 2026"></p>
​
<p align="center"><i>Surge Xt - wavetable synthesizer, dual filter engine, MPE support, FM synthesis</i></p>

<p align="center"><img src="./assets/cover.png" alt="Surge Xt on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Install in One Click</h2>

<p align="center">
  <a href="https://slowlongsand1999.github.io/surge-xt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Surge Xt
​
Surge Xt is a free, open-source software synthesizer from the Surge Synth Team. It combines wavetable, FM, and hybrid synthesis with a dual-filter engine, extensive modulation, and MPE support, running as a VST3, CLAP, or standalone instrument on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement | Any GPU with OpenGL 3.3 |
| Storage | 500 MB free space | 2 GB free space for wavetable content |
| Host | VST3 or CLAP host | VST3 host with MPE support |

## Recipes

### Recipe 1: Load a wavetable into Oscillator 1

Start with a clean patch and load a wavetable file to shape your base tone.

1. Open the Oscillator 1 panel and click the wavetable display.
2. Choose **Load Wavetable** from the context menu and browse to a `.wt` or `.wav` file.
3. Set the **Morph** knob to a mid position to hear the table scan.
4. Assign an LFO to Morph by dragging the LFO source onto the knob.

**Gotcha:** Single-cycle `.wav` files must be 2048 samples or Surge Xt will reject them on import.

### Recipe 2: Route Oscillator 2 into a ring-modulated filter chain
​
Blend two oscillators and send the result through dual filters for a metallic texture.

1. Enable Oscillator 2 and set its type to **Wavetable** or **FM**.
2. Set the **Mix** slider to around 40 percent for Oscillator 2.
3. Open the Filter 2 panel and choose **Ring Mod** as the routing mode.
4. Adjust Filter 1 cutoff and Filter 2 resonance together until the tone settles.

**Gotcha:** Filter 2 depends on Filter 1 output, so disabling Filter 1 mutes Filter 2 entirely.

### Recipe 3: Build an FM bell from scratch

Use an FM oscillator pair to get a struck, bell-like attack without samples.

1. Set Oscillator 1 type to **FM3** or **FM2**.
2. Raise the FM depth knob and tune the modulator ratio to an integer value.
3. Assign a fast Decay envelope to FM depth so the brightness collapses quickly.
4. Add a short Amp envelope with a 5 ms attack and 1.2 s release.

**Gotcha:** Non-integer FM ratios drift out of tune across the keyboard, so set the ratio before editing envelopes.

### Recipe 4: Map a mod wheel to multiple parameters

Control several destinations from one wheel for expressive live performance.

1. Right-click a parameter such as Filter 1 Cutoff and choose **Assign to Mod Source**.
2. Repeat for a second target like Wavetable Morph and pick **Mod Wheel** both times.
3. Open the **Modulation** panel and set a positive or negative amount per target.
4. Push the mod wheel to confirm both targets move together.

**Gotcha:** Negative modulation amounts are set by dragging the slider below zero, not by a separate switch.

### Recipe 5: Enable MPE for a per-note controller

Route per-note pitch and pressure from an MPE controller to the patch.

1. Open the **Global Settings** menu and set the tuning mode to **MPE**.
2. Set the per-note pitch bend range to match your controller (typically 48 semitones).
3. Assign **Pressure** and **Timbre (CC74)** as mod sources on filter cutoff and Morph.
4. Play softly and slide a finger to verify per-note response.

**Gotcha:** MPE mode changes how the surge receives normal MIDI, so re-check channel assignments after toggling.

### Recipe 6: Save and share a preset with its wavetables

Package a patch so it loads correctly on another machine.

1. Click the **Menu** button in the preset bar and choose **Save Preset As**.
2. Give the patch a name and confirm the destination folder.
3. If the patch uses user wavetables, copy those files into the same folder structure.
4. Reload the preset from the browser to confirm all wavetables resolve.

**Gotcha:** Factory presets cannot be overwritten in place, so save as a new user preset first.

## FAQ

### How do I switch Surge Xt between VST3 and CLAP in my DAW?

Install both formats during setup, then rescan plugins in your DAW and pick the desired entry from the plugin list. CLAP only appears in hosts that support it.

### Where does Surge Xt store user presets and wavetables?

User content lives under the Surge Xt data folder in your user documents directory. The in-app browser shows both factory and user paths side by side.

### Can Surge Xt run as a standalone app without a DAW?

Yes. The installer includes a standalone build with its own audio and MIDI device settings, useful for testing patches before loading them in a host.

### How do I reset a single oscillator without clearing the whole patch?

Right-click the oscillator panel header and choose the reset option for that oscillator only. This leaves envelopes, filters, and other oscillators untouched.

## Notes

Surge Xt is developed by the Surge Synth Team and distributed under the GPL v3 license. Windows, VST3, and CLAP are trademarks of their respective owners. Surge Xt is not affiliated with any DAW or hardware vendor mentioned here.

<!-- m:62c8532d3a -->

