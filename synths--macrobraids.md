# MACROBRAIDS

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 23 (decimal).** Create it in Synths with A on an empty cell, choose **MACROBRAIDS**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Choose MODEL 01 MORPH, hold a note and sweep TIMBRE and COLOR separately. Leave SHAPE/DRIVE at zero while learning the source sound. Lower CUTOFF or shorten the ADSR for a more contained phrase. Then assign a small LFO DEPTH to TIMBRE; use the model catalogue to explore other synthesis families.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | MODEL | 1 / `01` | Braids oscillator algorithm |
| PA2 | P1B | TIMBRE | 128 / `80` | Native Braids timbre macro |
| PA3 | P1C | COLOR | 128 / `80` | Native Braids color macro |
| PA4 | P1D | SHAPE | 0 / `00` | Post-oscillator wavefold; zero bypasses |
| PB1 | P2A | CUTOFF | 255 / `FF` | SVF low-pass frequency |
| PB2 | P2B | RESO | 0 / `00` | SVF resonance |
| PB3 | P2C | ENV AMT | 128 / `80` | Bipolar envelope depth; 80 is zero |
| PB4 | P2D | DRIVE | 0 / `00` | Transistor saturation; zero bypasses |
| PC1 | P3A | ATTACK | 8 / `08` | ADSR attack time |
| PC2 | P3B | DECAY | 100 / `64` | ADSR decay time |
| PC3 | P3C | SUSTAIN | 200 / `C8` | ADSR sustain level |
| PC4 | P3D | RELEASE | 85 / `55` | ADSR release time |
| PD1 | P4A | LFO RATE | 110 / `6E` | Sine LFO frequency |
| PD2 | P4B | LFO DEPTH | 0 / `00` | LFO modulation depth |
| PD3 | P4C | MOD DEST | 1 / `01` | Pitch, timbre, color, shape or cutoff |
| PD4 | P4D | MOTION | 0 / `00` | Stereo LFO movement; zero is centered |


## Model reference

MACROBRAIDS is a digital macro-oscillator synth using the original Mutable
Instruments Braids engine by Emilie Gillet. Select MACROBRAIDS in the Synths
model picker. Creating it grants one voice; Stretch grants more within the
existing twelve-synth-voice allocation. Sample voices retain their separate pool.

The screen follows PULSELINE: existing output GAIN, PAN, DRY and SB1–SB4 above a
single 4×4 matrix. D-pad selects, A+D-pad edits, and double A restores the default.
L/R switches output focus. Existing PRESET actions save/load CTS; project saving
retains the patch and allocation. No extra master gain or separate scene is added.

| IDs (hex) | Controls |
|---|---|
| 01–04 | MODEL, TIMBRE, COLOR, SHAPE |
| 05–08 | CUTOFF, RESO, ENV AMT, DRIVE |
| 09–0C | ATTACK, DECAY, SUSTAIN, RELEASE |
| 0D–10 | LFO RATE, LFO DEPTH, MOD DEST, MOTION |

MODEL exposes all 48 upstream models, 00–2F, with descriptive names. MOD DEST
selects PITCH, TIMBRE, COLOR, SHAPE or CUTOFF. Other controls use 00–FF.
ENV AMT 80 is zero, lower values invert the envelope; depth reaches approximately
six octaves. SHAPE 00 and DRIVE 00 bypass their respective stages; MOTION 00 is
centered. ADSR times span 1 ms–10 s, cutoff 20 Hz–20 kHz, LFO approximately
0.05–51.2 Hz and drive 0–24 dB. Velocity controls amplitude.

The compact filter/ADSR/LFO sketches are analytic illustrations, not measured
audio. Gate/envelope/LFO activity markers use the existing voice telemetry.
The first preview identifies the Braids model bank rather than inventing a
waveform for its complex algorithms.

Current P1A–P4D matrix commands address all sixteen primary parameters, including MOTION. Legacy V1–VF covers only the first fifteen. Table pitch/gain/pan and output sends remain active.
The internal LFO configuration is fully described by the matrix. Legacy generic
M1–M4 routes remain ignored, as for other self-contained synth architectures.

## Persistence and architecture

Synth type 23 appends MACROBRAIDS without reordering earlier IDs. All sixteen
values use existing CTS v3 and CTP/CTL v31+ preset payloads; no new schema or
format is introduced. Older model payloads and default patches remain readable.
Invalid model/destination values and old payloads claiming this model are rejected.
The wrapper version is 2, identified by stable synth/model/parameter IDs plus
the existing container schema. Runtime oscillator, envelope and random state
is never saved. The original TIMBRE/COLOR integer range is preserved internally;
editing and persistence use the existing byte-resolution controls.

OscillatorSynth owns preallocated per-slot MacroBraids state and continues to own
allocation, retirement, tracker controls and mixing. No second voice manager or
modulation framework exists. Braids runs natively at 48 kHz in 24-sample blocks; no downsampler is used. Note requests at another host
rate fail explicitly. The lite filter, envelope and mono drive operate at host rate. This changes
high-frequency aliasing and can change model character relative to the older
96 kHz engine; see the source README for the rate-conversion details.

Pinned upstream revisions, license, host patches and sample-rate details are in
the source README (repository reference: `../src/core/audio/Synth/microbraids/README.md`).

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/macrobraids.md`
- `src/core/audio/Synth/microbraids/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
