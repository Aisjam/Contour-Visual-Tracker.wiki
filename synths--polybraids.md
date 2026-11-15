# POLYBRAIDS

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 28 (decimal).** Create it in Synths with A on an empty cell, choose **POLYBRAIDS**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Create a module and check how many allocation cells it obtained. Play a chord, raise WIDTH and compare the mono sum, then choose a CHORUS character with a modest intensity. Lengthen ATTACK/RELEASE for a pad. For audible movement, choose a DESTINATION and MOTION shape and raise DEPTH; RATE alone does not create modulation.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | MODEL | 1 / `01` | Original Braids model |
| PA2 | P1B | TIMBRE | 128 / `80` | Native timbre macro |
| PA3 | P1C | COLOR | 128 / `80` | Native color macro |
| PA4 | P1D | DRIFT | 40 / `28` | Smooth voice drift, up to 15 cents |
| PB1 | P2A | WIDTH | 128 / `80` | Stable spreading and mono-compatible decorrelation |
| PB2 | P2B | CUTOFF | 210 / `D2` | Low-pass cutoff |
| PB3 | P2C | RESONANCE | 30 / `1E` | Bounded resonance |
| PB4 | P2D | CHORUS | 30 / `1E` | Five chorus characters and local intensity |
| PC1 | P3A | ATTACK | 140 / `8C` | Amplitude attack |
| PC2 | P3B | DECAY | 140 / `8C` | Amplitude decay |
| PC3 | P3C | SUSTAIN | 210 / `D2` | Amplitude sustain |
| PC4 | P3D | RELEASE | 170 / `AA` | Amplitude release |
| PD1 | P4A | RATE | 80 / `50` | Motion frequency |
| PD2 | P4B | DEPTH | 0 / `00` | Bipolar motion depth |
| PD3 | P4C | DESTINATION | 1 / `01` | Motion destination |
| PD4 | P4D | MOTION | 0 / `00` | Mathematical waveform |


## Model reference

POLYBRAIDS is append-only synth model 28 (internal name PolyBraids), category
Digital / Polyphonic. It uses the existing controller matrix, audition, tracker,
output sends, allocation and CTS/CTP persistence. New instances request six
contiguous free voice cells; constrained layouts grant the longest available
path up to six. STRETCH can grant up to the existing twelve-slot synth capacity.
This is a capacity limit, not a measured H700 performance guarantee.

## Controls

| Row | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| PA | MODEL | TIMBRE | COLOR | DRIFT |
| PB | WIDTH | CUTOFF | RESONANCE | CHORUS |
| PC | ATTACK | DECAY | SUSTAIN | RELEASE |
| PD | RATE | DEPTH | DESTINATION | MOTION |

MODEL uses MacroBraids' unchanged 00-2F model map. DESTINATION is 0-6; MOTION is 0-12.
Other parameters are byte values 00-FF. The existing P1A-P4D tracker matrix can
address all sixteen; legacy V1-VF addresses the first fifteen. D-pad selects,
A+D-pad edits, double A restores defaults, and the existing PRESET menu handles
CTS files. Y > CONFIG selects FREE, RETRIGGER, HOLD, ONCE or TEMPO SYNC.

The default patch is a slowly opening, lightly drifting pad. ADSR spans 1 ms to
10 seconds. Cutoff spans 20 Hz to 20 kHz; SVF resonance is capped at 0.85.
DRIFT uses independently seeded smooth random movement with a maximum 15 cents.
RATE spans 0.05-51.2 Hz, or cycles/quarter-note in TEMPO SYNC. DEPTH scales a
bipolar signal; PITCH reaches +/-12 semitones and CUTOFF +/-6 octaves.
CHORUS modulation changes intensity within the selected character, never its zone.

## DSP ownership

Each preallocated voice has exactly one existing microbraids::Engine wrapper
(the C++ namespace is macrobraids), one shared-library Envelope and one SVF.
The shared Braids engine now runs natively at 48 kHz without a downsampler.
Other host sample rates are explicitly rejected. Its voice filter uses the lite
SVF. See ../microbraids/README.md for rate retuning and sound changes.
Width, chorus and analogue drift remain active according to their authored controls.
There is no second imported Braids source tree or extra oscillator for width.
Original attribution, licensing and pinned upstream revisions remain in
../microbraids/README.md (repository reference: `../microbraids/README.md`) and its LICENSE file.

VoicePool remains the sole allocator and retains its deterministic stealing
policies. OscillatorSynth owns preallocated PolyBraids voice and output state.
Model/parameter changes adopt through existing immutable playback snapshots.
Inactive oscillators do not render; a short silent routing lifetime drains the
shared delay after envelope release. Hard cut clears the final group's history.

WIDTH uses stable slot positions and a constant-mid stereo spread. Two short
all-pass delays add equal-and-opposite side detail after the voice sum, preserving
the dry mono sum exactly. Chorus follows width. Width zero plus chorus dry is
centered mono unless explicit tracker/output pan is applied.

The opt-in Synth::outputGroup/processOutput hook aggregates one instrument's
voices before output sends. Track volume/mute is applied before the shared
processor. Each track retains its original dry contribution; the shared effect
residual is divided equally among participating notes before their instrument
output/send routing. Thus one instrument shared across tracks still has one
chorus, with explicitly shared wet ownership. Existing ungrouped backends retain
their normal render path. Separate audition backends have independent histories.

## Chorus

The shared effects/EnsembleChorus processor reuses effectDsp::DelayBuffer. Only
the selected configuration runs. Wet gain fades through dry before changing
configuration; delays use smoothed reads and bounded control-rate sine updates.
At local zero intensity processing bypasses and invalidates stale delay history.
Maximum wet blend is 35% (22% for Dimension).

| Character | Stored decimal codes | Character DSP |
|---|---|---|
| JUNO I | 0-50 | Slow single tap, warm wet filtering |
| JUNO II | 51-101 | Faster/deeper single tap, brighter wet filtering |
| JUNO I+II | 102-152 | Combined slow/fast taps |
| ENSEMBLE | 153-203 | Three phase-offset taps |
| DIMENSION | 204-254 | Shallow opposed stereo modulation |

Each zone has 51 intensity steps: 0%, 2%, ... 100%. Code 255 aliases Dimension
100%. The encoded byte is saved exactly, so zone/intensity survive round trips
without a new schema or redundant stored parameter. These are inspired-by
characters, not circuit emulations.

## Motion and compatibility

Shared mod/Motion.hpp supplies SINE, TRIANGLE, SAW, SQUARE, PULSE, SAMPLE HOLD,
SMOOTH RANDOM, PERLIN, Cycling EnvelopeELOPE, Exponential Decay, BOUNCE, CHAOS and EASE. It reuses
existing LFO/random/Perlin utilities; CHAOS is a bounded seeded logistic-map orbit.
The existing ModulationRouter routes the generated bipolar control, then the
architecture applies destination-specific scaling to runtime values. Controls
and modulation are smoothed at 1.5 kHz; saved preset values are never overwritten.
CYCLE uses DECAY/(DECAY+RELEASE) for rise proportion and RATE for total duration.
The amplitude ADSR remains independent. MacroBraids currently has a sine LFO
and stereo-motion parameter, so its existing parameter meanings are preserved.

Motion clock policy uses the existing first modulator's trigger field, exposed
through CONFIG; other legacy M1-M4 fields are inactive. All sixteen parameter
values, clock policy and existing metadata use CTS v5 / CTP v41 payloads.
No old synth/model/route IDs are reordered. CTI remains Contour's sample-instrument
container; synth patches use the existing CTS and project embedding paths.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `src/core/audio/Synth/polybraids/README.md`
- `src/core/audio/Synth/polybraids/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
