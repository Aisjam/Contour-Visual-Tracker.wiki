# ACIDLINE

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 20 (decimal).** Create it in Synths with A on an empty cell, choose **ACIDLINE**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Recall CLASSIC ACID. Sequence low notes on consecutive steps, then vary CUTOFF and RES before adding distortion. Place SLD on a target note to glide into it without a second envelope attack. Change velocity across the midpoint to explore accent. This is monophonic: shared references do not create independent acid voices.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | WAVE | 0 / `00` | See parameter mapping below. |
| PA2 | P1B | SHAPE | 128 / `80` | See parameter mapping below. |
| PA3 | P1C | SUB | 0 / `00` | See parameter mapping below. |
| PA4 | P1D | DETUNE | 128 / `80` | See parameter mapping below. |
| PB1 | P2A | CUTOFF | 86 / `56` | See parameter mapping below. |
| PB2 | P2B | RESO | 210 / `D2` | See parameter mapping below. |
| PB3 | P2C | ENV MOD | 200 / `C8` | See parameter mapping below. |
| PB4 | P2D | TRACK | 0 / `00` | See parameter mapping below. |
| PC1 | P3A | DECAY | 105 / `69` | See parameter mapping below. |
| PC2 | P3B | ATTACK | 0 / `00` | See parameter mapping below. |
| PC3 | P3C | ACCENT | 180 / `B4` | See parameter mapping below. |
| PC4 | P3D | SWEEP | 130 / `82` | See parameter mapping below. |
| PD1 | P4A | DRIVE | 18 / `12` | See parameter mapping below. |
| PD2 | P4B | TONE | 128 / `80` | See parameter mapping below. |
| PD3 | P4C | BITE | 30 / `1E` | See parameter mapping below. |
| PD4 | P4D | CURVE | 128 / `80` | See parameter mapping below. |


## Model reference

ACIDLINE is a monophonic BASS / ACID subtractive instrument, model ID 20.
Its implementation lives in `src/core/audio/Synth/acidline`. Creation and
Y -> MORE -> CONFIG / FACTORY -> CLASSIC ACID use the same default patch.
The existing Synth Edit screen presents the PULSELINE 4x4 layout. No M1-M4
controls, assignments, source processing or route offsets run for this model,
as explicitly requested. Stored legacy modulation fields remain round-trippable
but have no audible effect. There is no separate sequencer or panel.

## Parameters

The third display row is ATTACK, DECAY, ACCENT, SWEEP. ATTACK retains ID 0A
and DECAY retains ID 09; controller movement and range selection follow their
display positions. Presets and tracker automation retain their original meanings.

IDs are 1-16 (hex 01-10). Values are persisted in the existing override words;
-1 means the model default. WAVE is 0-1; all others are 0-255.
The descriptor includes range, default, unit, scale and persistence flag.
Modulation destinations are Off because M1-M4 is disabled.

| ID | Label | Default byte | DSP mapping |
|---|---|---:|---|
| 01 | WAVE | 0 | 0 saw, 1 square |
| 02 | SHAPE | 128 | Curved saw / 5-95% pulse width |
| 03 | SUB | 0 | 0-100% octave-down square; zero disables lookup |
| 04 | DETUNE | 128 | Approximately -20 to +20 cents; 128 exactly zero |
| 05 | CUTOFF | 86 | 20-20000 Hz logarithmic, bounded to sample-rate/5 |
| 06 | RESO | 210 | 0-100% shared ACID feedback |
| 07 | ENV MOD | 200 | Up to five octaves, accent adds depth |
| 08 | TRACK | 0 | 0-100% pitch tracking, relative to MIDI 48 |
| 09 | DECAY | 105 | 40 ms-2 s logarithmic; accent shortens it |
| 0A | ATTACK | 0 | 1-200 ms logarithmic |
| 0B | ACCENT | 180 | Amplitude, envelope speed/depth and sweep intensity |
| 0C | SWEEP | 130 | 30 ms-3 s capacitor discharge time constant |
| 0D | DRIVE | 18 | 0-24 dB transistor drive |
| 0E | TONE | 128 | Existing transistor tone, 0-100% |
| 0F | BITE | 30 | Pre-filter rational saturation, zero transparent |
| 10 | CURVE | 128 | Decay exponent ~0.25-4; 128 linear |

Base/default values are read first; tracker V1-VF replaces the corresponding
first fifteen controls; values are clamped, converted and smoothed. CURVE remains
editable and saved but has no sixteenth V opcode, matching PULSELINE. WAVE changes
deterministically at the host control boundary. There is no added glide control.
Instrument output gain/pan/dry/sends, Table gain/pitch/pan and tracker gain/pan
retain their established routing.

## Runtime and DSP reuse

OscillatorSynth grants one existing VoicePool slot per instrument, even if a
malformed/old allocation offers more cells. The model's maximumPolyphony=1 also
prevents editor Stretch/Join from creating polyphony. A new note reuses that
instrument's voice across PRE selections and tracks, retargets pool ownership,
starts filter attack from the current value, and preserves oscillator phase and
accent capacitor charge. Latest note wins; there is no hidden held-note stack.

Tracker Slide already consumes the target note into a per-sample pitch offset,
so no second note-on or attack is generated. The voice reads that offset directly;
no redundant glide or event-schema extension is needed. OFF ramps VCA down over
3 ms and allows distortion/DC tails; explicit CUT follows the existing immediate
reset semantics. Velocity remains proportional amplitude; above midpoint it also
continuously charges the accent circuit. Consecutive accents approach a bounded
capacitor rail. A silent VCA skips oscillator lookup/filter processing while charge
and distortion tails discharge. A negligible capacitor value retires the slot.

The shared WaveformBank supplies harmonic-limited saw/pulse/sub reads. Saw shaping
adds controlled quadratic curvature. BITE precedes a 30 Hz input coupling highpass.
The shared AcidFilter uses a coupled half-capacitor trapezoidal state-space ladder,
input saturation and bounded states, with a feedback highpass. It is reused without
changing other synth filters. It is an acid-inspired approximation, not a full
nonlinear diode circuit solver. Cutoff coefficients update every 32 samples with
log-domain smoothing; parameter, envelope and VCA processing runs each sample.

SaturationProcessor is reused directly, algorithm 3 (TRANSISTOR), fully wet,
neutral bias. Its settings/history are independent per voice. It supplies existing
10 ms parameter smoothing, tone filtering and DC removal. No Effects UI, send-slot
processor or master instance is instantiated. Its quartic knee has 4x small-signal
gain; ACIDLINE applies -12 dB minus 0.35 times DRIVE dB internally. This is approximate
compensation, not loudness normalization. Existing effect code and mappings are
unchanged. The shared transistor processor performs no oversampling; ACIDLINE
also leaves oversampling off. Band-limited sources reduce oscillator aliasing,
but extreme curvature/BITE/resonance/DRIVE can still alias. Hardware listening and
spectral acceptance remain outstanding.

No callback heap allocation, lock, file IO or logging is introduced. Prepared banks
remain owned/retired by existing playback snapshots; private DSP is preallocated
per bounded synth slot. The existing Signal audio profiler includes ACIDLINE.

## Persistence

Model 20 is appended; no existing wire IDs or parameter assignments move. CTS v3
and CTP v31+ already store all sixteen parameters, so there is no new payload or
schema version. Readers accept the new model via the existing enum validation;
older applications reject the unknown model. Pre-v31 payload readers reject it
because the required sixteenth parameter field is absent. Runtime states are not
serialized. `CLASSIC ACID.cts` is encoded using OscillatorSerializer, with explicit
factory overrides; common save/load and project persistence remain authoritative.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/acidline.md`
- `src/core/audio/Synth/acidline/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
