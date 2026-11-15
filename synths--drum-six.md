# Drum Six

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 25 (decimal).** Create it in Synths with A on an empty cell, choose **Drum Six**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Recall SIX KIT and program kick 60, snare 61 and closed hat 66. Add open hat 65. Sweep MET TONE while triggering hats, then adjust OH DEC and CH DEC independently. Keep the note map visible: Drum Six does not use Drum Eight’s hat pitches.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | BD TUNE | 124 / `7C` | Bass drum frequency |
| PA2 | P1B | BD DEC | 148 / `94` | Bass drum decay |
| PA3 | P1C | BD PUNCH | 70 / `46` | Bass drum pitch and attack |
| PA4 | P1D | SD TONE | 210 / `D2` | Snare resonator frequency |
| PB1 | P2A | SD NOISE | 130 / `82` | Snare noise and body balance |
| PB2 | P2B | SD DEC | 130 / `82` | Snare decay |
| PB3 | P2C | LT TUNE | 160 / `A0` | Low tom frequency |
| PB4 | P2D | HT TUNE | 78 / `4E` | High tom frequency |
| PC1 | P3A | TOM DEC | 231 / `E7` | Shared tom decay |
| PC2 | P3B | MET TUNE | 128 / `80` | Metallic oscillator tuning |
| PC3 | P3C | MET TONE | 144 / `90` | Metallic filter brightness |
| PC4 | P3D | CY DEC | 192 / `C0` | Cymbal decay |
| PD1 | P4A | OH DEC | 205 / `CD` | Open hat decay |
| PD2 | P4B | CH DEC | 205 / `CD` | Closed hat decay |
| PD3 | P4C | ACCENT | 128 / `80` | Velocity and transient response |
| PD4 | P4D | DRIVE | 0 / `00` | Output saturation |


## Model reference

Select **Drum Six** in Synths. The existing factory menu restores **SIX KIT**.
Seven procedural percussion voices live in `src/core/audio/Synth/Drum Six/`.
Model ID **25** is appended; DRUM (22), MACROBRAIDS (23) and Drum Eight (24)
retain their IDs. No samples are loaded by this synthesizer.

## Notes and ownership

| Note (MIDI convention used by the existing kits) | Sound |
|---|---|
| C4 / 60 | Bass drum |
| C#4 / 61 | Snare |
| D4 / 62 | Low tom |
| D#4 / 63 | High tom |
| E4 / 64 | Cymbal |
| F4 / 65 | Open hat |
| F#4 / 66 | Closed hat |

As with DRUM/Drum Eight, pitches 0–59 extend the kick chromatically; pitches above
66 are rejected before allocation. Chain transposition retains the existing
behavior of transposing the dispatch note; it can select a different drum.
Pitch slides and Table pitch bend the sounding kit without reselecting its voices.

One synth instance consumes one host allocation with a twelve-hit pool. Each of
its seven sounds has at most one active hit; a repeat replaces that hit. Triggering CH chokes all OH hits over 2 ms. OFF and ordinary
note replacement preserve tails; CUT/Stop clears them. Multiple tracks using the
same instance share its kit and choke group; the latest triggering track owns
its output routing, matching the existing drums. Separate instances give separate
routing. Existing dry output, four sends, pan, gain, recording and master paths
are retained. Audio has no filesystem, SDL, locks, heap allocation or logging.

## Parameter matrix

The panel labels are **PA1–PD4**. Contour's existing tracker commands spell the
same row-major addresses **P1A–P4D**. Stable parameter IDs remain 1–16, with byte
values 0–255. There is no M1–M4 processing or separate P0–PF page.

| Panel | Tracker | Name | Physical range | Default byte |
|---|---|---|---|---:|
| PA1 | P1A | BD TUNE | 40–110 Hz | 124 |
| PA2 | P1B | BD DEC | 60–900 ms | 148 |
| PA3 | P1C | BD PUNCH | 0–100% | 70 |
| PA4 | P1D | SD TONE | 130–400 Hz | 210 |
| PB1 | P2A | SD NOISE | 0–100% | 130 |
| PB2 | P2B | SD DEC | 40–500 ms | 130 |
| PB3 | P2C | LT TUNE | 70–220 Hz | 160 |
| PB4 | P2D | HT TUNE | 140–440 Hz | 78 |
| PC1 | P3A | TOM DEC | 60–650 ms | 231 |
| PC2 | P3B | MET TUNE | 0.5–1.989×; 128 = 1× | 128 |
| PC3 | P3C | MET TONE | 0–100% | 144 |
| PC4 | P3D | CY DEC | 100–3000 ms | 192 |
| PD1 | P4A | OH DEC | 80–1500 ms | 205 |
| PD2 | P4B | CH DEC | 15–250 ms | 205 |
| PD3 | P4C | ACCENT | 0–100% | 128 |
| PD4 | P4D | DRIVE | 0–100% | 0 |

Frequency, decay and metallic tuning use perceptual/exponential mappings.
Decay controls specify nominal 60 dB attenuation, not T95 energy duration.
High-tom decay is about 0.714× the shared value; snare body has half the noise's
decay duration. Hits retire at roughly 100 dB attenuation. Accent changes the
velocity response, kick sweep/excitation and snare noise transient, rather than
acting solely as master volume.

All sixteen controls support saved overrides, reset, controller editing and the
existing contextual tracker matrix. Changes to active hits are smoothed over
approximately 3 ms at a 32-sample control interval; the initial idle trigger takes
the prepared values immediately. Pitch motion is also smoothed. Expensive physical
mappings are cached until their values change. Filter coefficients update only
when brightness changes; resonator rotation is recalculated when pitch/damping
changes. Inactive hits are skipped and entirely idle kits skip rendering.

This follows the current architecture: synths do not execute the obsolete generic
M1–M4 routes. Table matrix commands remain unsupported by the existing Table
dispatcher; Table pitch/gain/pan still work. No claim of new arbitrary LFO-to-matrix
routing is made.

## DSP calibration

Kick and toms use impulse-excited resonators and short downward pitch transients.
Snare combines two resonators with separately enveloped band-pass noise. A single
phase-continuous six-pulse source supplies the cymbal and hats while the kit is
active. The frequencies are approximately 246.416, 308.020, 367.003, 418.161,
440.403 and 627.241 Hz; they are ideal component-derived values, not measurements
of the comparison unit. See [the circuit analysis and linked service notes](https://www.baratatronix.com/blog/606-cymbal-and-hi-hat-synthesis).

Cymbal mixes high and low band-pass paths. Hats use the high path followed by a
high-pass section. PolyBLEP reduces pulse aliasing; extreme tuning and saturation
are not alias-free. Output has a 15 Hz DC blocker. NaN controls are sanitized and
frequencies are bounded against the actual sample rate.

The model is **606-inspired**, not circuit-accurate. It omits component tolerance,
transistor-level nonlinearities, the original shared tom-rumble circuit and
tempo-derived OH gate behavior; OH decay is deliberately under PD1 control.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/drum-six.md`
- `src/core/audio/Synth/Drum Six/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
