---
title: "Release Notes"
description: "Latest updates and changelog for the LucidHarmony MIDI plugin."
---

## 1.4.0: January 10, 2027

_Follow Me, ensembles, and a smarter Harmonic Explorer_

- **Follow Me** — Play a line on your MIDI keyboard and LucidHarmony answers with voice-led four-part chords, written to the tape as you play. Unlike Create, it does not steer away from chords already heard, so your line can come home to the tonic.
- **Ensembles** — Choir, string quartet, brass, pad stack, boys choir, women's choir, or woodwind quartet. Multi-track MIDI is named to match.
- **Harmonic Explorer** — Next chords are laid out around the circle of fifths. Hover to hear, click to add, replace, or insert.
- **Intuitive and Advanced views** — Intuitive gives you a few dials. Advanced is the full set of controls.
- **Presets** — Factory and your own presets save style (model, voicing, richness, Infinite) and leave your key, note length, and start chord alone.
- **Infinite mode** — Keeps adding chords while you play.
- **Predictability** — One dial now behaves the same in Generate, Infinite, and MIDI drag.
- **More musical chords** — Fewer stray chords borrowed from the parallel key, and more varied voicing when a chord returns.
- **Resizable window** — Drag the bottom-right corner, or choose 75%–150% from the new UI size button at the top right. The window opens smaller if it would not fit your screen, so the bottom of the plugin is no longer cut off on small laptop screens (for example in Reaper on Windows at 125% scaling). Your size is remembered on this computer.
- **Undo** — 50 steps, saved with your project.
- **MIDI drag** — After you drag MIDI onto a track, Play uses that DAW region. Click the tape banner to audition LucidHarmony again.

### Bug miners, hard at the coalface

- Your license key would get forgotten between launches. Fixed.
- A license check that got no answer would sit on "Validating..." forever. It now gives up after 30 seconds.
- A new license key that was rejected could show as licensed the next time the plugin loaded. Fixed.
- Playback on an empty track was sometimes muted by the host. Fixed.
- Dragging MIDI to a track could make both the DAW and LucidHarmony play at once. Fixed.
- In Infinite mode, a MIDI drag of a short tape added extra chords until it had 100. A drag now exports only what is on the tape. Fixed.
- Some chords had the wrong color and tooltip on the tape and in the Harmonic Explorer: IV showed as tonic, vi as dominant, and iii as neither. They now show as predominant, tonic, and tonic. Create, Infinite, and Follow Me use the same labels to choose chords, so expect slightly different progressions. Fixed.
- Third-inversion seventh chords, such as V2, were named and played as plain triads. In C major, V2 came out as G/D. It is now G7/F on the tape, in playback, and in exported MIDI. Fixed.
- In major keys, some borrowed diminished chords played a half step too high, mostly with the Beethoven model. In C major, #viio7/ii was built on D. It is now C#o7, which leads into Dm. Fixed.
- Flat chord names showed a minus sign, such as B- for B flat. They now read Bb. Fixed.
- The start chord in minor keys came back wrong after reloading. Fixed.
- Saving a project could keep a stale sequence. Fixed.
- Tape highlights stuck around after deleting or replacing a chord. Fixed.
- A longer chord could swallow the rest of the tape. Fixed.
- With Windows display scaling above 100%, the CLAP window was cut off on the right and at the bottom. Fixed.

1.4.0 is available for **macOS** (Apple Silicon, macOS 13.3+), **Windows** (64-bit, Windows 10 or later), and **Linux** (64-bit). Formats are **AU** (macOS only), **VST3**, and **CLAP**. Intel Macs stay on 1.2.x.

Known issues:
- Follow Me only works when there's an instrument on the track. Fixed in the next release.
- Clicking a chord on the chord tape to hear it also switches you to the Harmonic Explorer tab. Fixed in the next release.

## 1.3.0: June 19, 2026


_Complete rewrite of the AI training and inference & a new non-chord tones feature_

- **Transformer AI architecture** — We kept enhancements to harmonic analysis we made a month or two back, but rewrote the training and inference to use a transformer AI architecture instead of the legacy LSTM. We conducted double-blind tests and can show this is objectively more interesting and pleasing.
- **Non-chord tones** — We enhanced the voicing generator to let you configure non-chord tones in MIDI output. If you use suspension NCT with the Corelli AI model, for example, you might be surprised by how authentic it can feel. We hope you like it.
- **Relentless bug fixing** — We got valuable feedback from you all as always on missing features and broken things. Thanks especially to Frank for some truly outstanding bug reports and beta testing on Windows Reaper.

Known issues:
- In Reaper on Windows, pressing DAW transport with LucidHarmony in an instrument track can cause a crash. We are actively investigating. The solution is to drag MIDI from a dedicated instance of LucidHarmony in a separate track. Apologies for the inconvenience.

## 1.2.5: April 27, 2026

_Always improving the AI model, chord sequence editing, and a new lick of paint_

- **AI Model improvements** — We extract chords with more fidelity when non-chord tones (passing notes, suspensions, and so on) are present.
- **Harmony editor** — You can now drag chords around in the chord sequence, delete them, insert new ones, and use the Harmony Explorer to change chords.
- **UI tweaks** — We designed a different look and updated UI components to use it.
- **Bug elves hard at work** — We got a lot of feedback about bugs including things that were completely broken to minor typos. We believe we fixed everything except that annoying CLAP graphics issue, which prevents users from entering a license key. We just can't reproduce it! You have our profuse apologies. (You know who you are.)

## 1.2.4: April 12, 2026 

_Enhanced harmonic richness tools & chord identification by harmonic role_

- **The Richness dial has been enhanced** — Now you can specify which extended chords you want the richness bias to generate more of.
- **Chord annotations** — The role of the chord and inversion in the scale is identified by color and descriptive tooltip.
- **Harmonic extraction improvements** — The way figured basses are extracted from the source MIDI has been improved. This lets us use more accurate harmonic modeling. The AI models have been retrained on the enhanced harmonic analysis. You can see the benefits in generated sequences because stepwise bass lines are significantly more fluid.
- **Voice leading improvements** — We built in more music theory about chord voicing. This means that the roles of notes in a chord are used more effectively in voice leading.
- **Chord notation is more consistent** — We devised a method of chord aliasing, which lets us use simpler chord names in four-part harmony. This makes the chord tape less cluttered.
- **No automatic harmony generation** — We removed the option to regenerate the sequence on DAW transport play. Now, all actions — like changing the starting chord — highlight the Generate button. It's always up to you when you want to create a new sequence.

Known issues:
- There is a redraw bug in the CLAP version that prevents you entering your license key. Don't worry: Nothing stops working.

## 1.2.3: March 31, 2026

_Windows support & quality-of-life improvements_

- Added Windows support
- LucidHarmony no longer clears chords when you change settings
- 100 settings and chords in undo/redo history
- The single randomness setting has now been split out to 2 separate controls that let you increase likelihood of rarer chord combinations and the presence of extended chords independently
- Other small UX improvements

## 1.2.2: March 24, 2026

_Closed Beta Release_

- Windows support

## 1.2.1: March 17, 2026

_Fixed a bug preventing Ableton Live from loading the plugin_

- The plugin is now correctly signed and should load in all versions of Ableton Live

## 1.2.0: March 10, 2026

_Infinite mode & major/minor AI improvements_

- New "Infinite mode"
  - Just press play, sit back, and listen to an endless stream of harmony
  - Configured the same way you do with the generated sequences
  - You can stop and drag the entire sequence to a track at any time
- Better AI model support for major/minor modes
  - The model is trained to more faithfully follow mode harmonies
- Lots of bug fixes and improvements

## 1.1.0: February 26, 2026

_Improved chord generation_

- Top-to-bottom rewrite of how notes are generated from the AI model
- Replaced tons of special cases and logic with a more robust approach using extensive off-line music theory data
- We now use exactly the same music theory for both chord extraction and generation, so the code is only in one place
- As a consequence, harmonies are cleaner and rules consistent
- We hope you'll agree it's a big win for voicing leading

## 1.0.6: February 11, 2026

_License keys_

- License key registration and checking
- Custom remote API AWS stack for Gumroad license key registrations and checking
- Updated UI for license key, including a tiny nag, which will not stop the app from running

## 1.0.5: February 2, 2026

_Internal improvements_

- Internal refactoring to improve code quality
- Rework of build process to use GitHub Actions

## 1.0.4: January 14, 2026

_DAW citizenship improvements_

- Correct MIDI priority so when a track already contains MIDI data, the plugin passes the existing MIDI data to the host
- Refined chord selection to ignore duplicate chords when they are generated from candidates with different note lengths in the training data
- Fixed an issue where generated chords always had length 1

## 1.0.3: December 30, 2025 (public beta)

- Installer refinements
- Cosmetics and minor bug fixes
- Improvements to harmonic sequence generation for the first few chords

## 1.0.2: December 30, 2025 (public beta)

- Finally found and fixed the [X]Maj7/[Y] bug in minor keys
- Duration-aware models are now the default, even when duration is turned off
  - This doesn't affect the actual durations in non-duration mode
- Model resources are bundled rather than installed as separate files
- Internal refactoring to improve code quality
- GitHub Actions for all builds
- MIDI export respects the actual chord sequence length after edits in the Harmonic Explorer
- Clarified guidance on using the audio thread for non-audio tasks
  - Sorry for the detail, but this was A LOT of work 🤣

## 1.0.1: December 27, 2025

- Bug fixes and performance improvements
- Improved chord voicing algorithms
- Better voice leading in harmonic explorer
- Enhanced harmonic progression suggestions
- Updated documentation and examples
- Implemented optional duration-aware models
- Implemented a unified harmonic model over all MIDI files in the corpus

## 1.0.0: December 11, 2025

- First public beta release
- AU only on Mac (Apple Silicon)
- Harmonic analysis and generation for fixed-length chords
- Multiple composers modeled with distinct harmonic styles
- Harmonic Explorer for building custom progressions
- Configurable 4-part harmony generation
- MIDI export capabilities
