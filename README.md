<p align="center">
  <img src="docs/images/banner.png" alt="Onyx, a synthesizer you wire together" width="100%">
</p>

<p align="center">
  <a href="https://github.com/IonlyDJonVinyl/Onyx/releases/latest"><img src="docs/images/download-windows.png" alt="Download for Windows" height="46"></a>
  &nbsp;
  <a href="https://github.com/IonlyDJonVinyl/Onyx/releases/latest"><img src="docs/images/download-mac.png" alt="Download for Mac" height="46"></a>
</p>

Onyx is a synthesizer for Windows and Mac in which every part of a sound is a card:
oscillators, filters, envelopes, effects. You see the whole sound at once, and you
change it by pulling a cable. Your Serum 2 presets open in it too, as patches you can
take apart.

![A lead sound in Onyx, with its oscillator open in the inspector](docs/images/patch.png)

## What is in it

**Sound sources**
- Wavetable oscillators with up to 16 unison voices, and 38 warps, two at a time: sync, bend, fold, FM, ring modulation and more
- A wavetable editor: draw waves, set harmonics one by one, or load audio
- A sampler for WAV, AIFF, FLAC and SFZ, which also plays samples as grains, or from their spectrum: stretched, frozen or smeared at any pitch
- White, pink and brown noise, and a Geiger counter

**Shaping**
- 75 filter modes: clean, warm, ladder, acid, diode, combs, flangers, phasers and morphs between types
- Envelopes with curves you bend, and LFOs you draw, sync, let wander or take from a wavetable
- Nearly every knob takes a cable, and so do velocity, aftertouch, the mod wheel and chance
- 16 macros, each reaching as many knobs as you like

**Effects**
- 20 kinds of distortion, a compressor with limiter and three-band modes, and an EQ
- Reverb, delay, and a convolver for your own impulse responses
- Echoes, pre-delays and sweeps that follow the tempo of your song
- Chorus, flanger, phaser, hyper, dimension and a frequency shifter
- Splitters for up to five bands, or middle and sides, that add up exactly level again
- Feedback: lead sound back to earlier in the patch, per note and in tune, or after a set time
- Resonator: a click or some noise becomes a string, bell, tube or plate, per note and in tune
- Splitters that listen: attack and rest, loud and quiet, tone and noise, low and high keys. The parts add up exactly
- Follower: how loud a sound is, or the note it sings, moves a knob or plays another sound
- Chord: every note knows whether it is the lowest, the highest or the newest one
- Chance: every note, or a whole chord, goes one of four ways, at random or in turn, also in a loop
- Memory: a note knows what an earlier note was
- A mixer with volume, pan, mute and solo for up to six sounds

**Working with it**
- 115 sounds to start from: basses, drums, leads, keys, plucks, pads and effects, twelve that search through a recording (Spectral), and a Showcase of what the newest cards can do
- Any order, any number: put two filters after the reverb if you want to
- Pull a cable loose and let go to remove it, or drop a new one anywhere to pick what goes there
- Several cables on one port each show their name, so you pull the one you mean
- Switch an effect off, rename it, or swap it for another on the same cables
- The wheel turns knobs, steps through lists and tables, and tries the next preset
- Put any part of a patch in a module: one card you can open, name, save and use again in other patches
- Tidy lays out a tangled patch in one click, and every edit can be undone
- A preset browser with search, favourites and recent sounds
- A saved sound brings its own wavetable along, exact to the last bit, and Onyx lets you point to a file that is missing
- Effects rest once they have rung out, which saves processor time
- Onyx tells you when there is a new version, and installs it if you say so

<table>
  <tr>
    <td width="50%"><img src="docs/images/wavetable-editor.png" alt="The wavetable editor"></td>
    <td width="50%"><img src="docs/images/grains.png" alt="A sample played as grains"></td>
  </tr>
  <tr>
    <td>Draw a wave, or build it from its harmonics.</td>
    <td>Play a sample as a cloud of grains.</td>
  </tr>
</table>

![The preset browser with the sounds that come with Onyx](docs/images/browser.png)

## Coming from Serum

Open a Serum 2 preset (`.SerumPreset`) or a Serum 1 preset (`.fxp`) from the browser, or
drop it on the window. It becomes a normal
Onyx patch, cables and all. Most sounds come across close to the original; some use
parts Onyx does not have yet, such as the arpeggiator and clips. The browser says for
each preset what is missing or approximated.

## Install

Every download holds the VST3 and a standalone app, and on a Mac the Audio Unit as well.

- **Windows:** put `PEPPY Onyx.vst3` in `C:\Program Files\Common Files\VST3`.
- **Mac (Apple and Intel):** put `PEPPY Onyx.vst3` in `/Library/Audio/Plug-Ins/VST3` and
  `PEPPY Onyx.component` in `/Library/Audio/Plug-Ins/Components`. Apple has not notarized
  the build yet, so macOS blocks it until you run
  `sudo xattr -dr com.apple.quarantine` on each of them.

Then let your DAW look for new plug-ins. Onyx is an early version: keep a copy of
projects that matter.

## Good to know

Onyx is not made by or connected to Xfer Records. Serum is their trademark. Onyx
reads presets you already have; it holds no Serum presets, tables or samples.

Onyx is free to use, also in commercial productions. The source code is not public;
see [LICENSE](LICENSE). Parts by others keep their own licence: JUCE, Zstandard,
sse2neon and the Manrope font ([notices](THIRD_PARTY_NOTICES.md)).
