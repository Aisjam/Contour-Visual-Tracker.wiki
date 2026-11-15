# Drum Eight

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 24 (decimal).** Create it in Synths with A on an empty cell, choose **Drum Eight**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Recall EIGHT KIT. Sequence kick 60, snare 61 and closed hat 72. Insert open hat 73 before a closed hat to hear the two-millisecond choke. Compare BD DEC and BD TONE on repeated kicks. For independent routing of different parts, use separate instances rather than assuming tracks sharing the kit have independent outputs.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | BD TUNE | 100 / `64` | Bass drum fundamental |
| PA2 | P1B | BD DEC | 150 / `96` | Bass drum decay |
| PA3 | P1C | BD TONE | 70 / `46` | Bass drum transient brightness |
| PA4 | P1D | SD TONE | 128 / `80` | Snare body balance |
| PB1 | P2A | SD SNAP | 180 / `B4` | Snare noise intensity |
| PB2 | P2B | SD DEC | 125 / `7D` | Snare decay |
| PB3 | P2C | TOM TUNE | 128 / `80` | Tom and conga frequency multiplier |
| PB4 | P2D | TOM DEC | 128 / `80` | Tom and conga decay multiplier |
| PC1 | P3A | CLAP | 128 / `80` | Clap burst spacing and count |
| PC2 | P3B | CLP TAIL | 125 / `7D` | Clap independent tail decay |
| PC3 | P3C | HAT TONE | 150 / `96` | Metallic filter brightness |
| PC4 | P3D | CH DEC | 90 / `5A` | Closed hat decay |
| PD1 | P4A | OH DEC | 150 / `96` | Open hat decay |
| PD2 | P4B | CY DEC | 150 / `96` | Cymbal decay |
| PD3 | P4C | MET TUNE | 128 / `80` | Metallic frequency multiplier |
| PD4 | P4D | DRIVE | 0 / `00` | Shared output drive |


## Model reference

Drum synths now cut the previous hit of the same sound on retrigger, while
other drums retain their tails. See drum retriggers (repository reference: `audio-playback.md#drum-retriggers`).

Select **Drum Eight** in Synths. CONFIG / FACTORY restores **EIGHT KIT**.
This is a separate model (append-only ID 24); existing DRUM presets retain ID 22
and their original sound map. No samples are used.

## Notes

The C4=60 convention below uses MIDI numbers. As with DRUM, lower notes extend
the chromatic kick; notes above 75 are ignored before host allocation.

| MIDI | Note | Sound |
|---|---|---|
| 0–60 | through C4 | Kick (chromatic below 60) |
| 61 | C#4 | Snare |
| 62–64 | D4–E4 | Low, mid, high tom |
| 65–67 | F4–G4 | Low, mid, high conga |
| 68 | G#4 | Clap |
| 69 | A4 | Maracas |
| 70 | A#4 | Cowbell |
| 71 | B4 | Cymbal |
| 72 | C5 | Closed hat |
| 73 | C#5 | Open hat |
| 74 | D5 | Rimshot |
| 75 | D#5 | Claves |

Closed hats release every open hat over two milliseconds. Normal note-off and
logical note replacement preserve tails. CUT/Stop clears them. Multiple tracks
sharing one allocation share its kit; the latest triggering track owns routing,
as with DRUM. Separate instances provide independent routing.

## Parameters

UI labels P0–PF correspond to stable stored IDs 1–16. All values are bytes
0–255; unset values use these defaults. Frequencies, durations and multipliers
use exponential mappings. Durations denote 60 dB attenuation; hits retire near
100 dB attenuation. A 20 Hz DC blocker reduces subsonic energy.

| UI | Name | Range | Default byte |
|---|---|---|---:|
| P0 | BD TUNE | 31.5–126 Hz at MIDI 60 | 100 |
| P1 | BD DEC | 80–3200 ms | 150 |
| P2 | BD TONE | 0–100% transient | 70 |
| P3 | SD TONE | 0–100% body balance | 128 |
| P4 | SD SNAP | 0–100% noise | 180 |
| P5 | SD DEC | 60–900 ms | 125 |
| P6 | TOM TUNE | 0.5–1.989× (128 = 1×) | 128 |
| P7 | TOM DEC | 0.5–1.989× (128 = 1×) | 128 |
| P8 | CLAP | 3–4 bursts, 7–15 ms spacing | 128 |
| P9 | CLP TAIL | 60–720 ms | 125 |
| PA | HAT TONE | Metallic band balance | 150 |
| PB | CH DEC | 45–900 ms | 90 |
| PC | OH DEC | 200–4000 ms | 150 |
| PD | CY DEC | 600–6000 ms | 150 |
| PE | MET TUNE | 0.5–1.989× (128 = 1×) | 128 |
| PF | DRIVE | 0–100% shared saturation | 0 |

Toms rest at 95/145/195 Hz with 590/390/290 ms decay; congas at
200/285/410 Hz with 530/270/240 ms decay, before macro scaling. Kick onset is
1.6 times resting pitch with a 6 ms sweep time constant. Its decay retains an
80-3200 ms range but uses a curved control response, giving about 1.46 s at
factory value 150. Snare body is 172/339.5 Hz, with a quieter upper resonance
and approximately 4450 Hz noise voicing following the listening selection.
The snare noise band-pass and high/low cutoffs use audition version 5:
13 semitones above the original 2100 Hz voicing (a factor of 2^(13/12)).
Body frequencies and envelopes are unchanged.
Rimshot uses 1700/4029 Hz;
claves 2500 Hz with a 68 ms decay. Cowbell uses the shared 540/800 Hz pulses.
Durations describe nominal envelope T60, not total audible length or energy T95.
Filters and oscillators clamp to safe fractions of the actual sample rate.

## 808 fidelity revision

See the comparison report (repository reference: `drum-eight-comparison.md`) for before/after metrics,
source provenance, revised audio, validation results and remaining mismatches.
The original comparison artifacts are preserved in `build/drum-eight-comparison`;
new renders are in `build/drum-eight-808-revision`.

## Authored control panel

The Synth edit view loads `Asset/Glyphs/Synths/Drum Eight.ctg` and its Programmer
regions. Fifteen two-cell pots and a centred four-cell DRIVE pot retain P0�PF
bindings, with two-cell hexadecimal values at the authored positions. The six
top-row pot faces use `core`; other faces use `textPrimary`. D-pad navigation
follows the visible pot positions. Missing or invalid artwork retains the numeric
slider panel. The packaged CTG references its bank by relative path; no masks are
embedded in the composition. The text companion is retained as authoring metadata.

`synth_tools_render` writes `drum-eight-artwork.bmp` and checks spatial navigation
and controller editing.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/drum-eight.md`
- `src/core/audio/Synth/Drum Eight/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
