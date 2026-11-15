# PULSELINE 101

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 19 (decimal).** Create it in Synths with A on an empty cell, choose **PULSELINE 101**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Load INIT or create the default patch. Trigger a held mid-register note, raise SAW and keep the other oscillator levels low. Lower CUTOFF, then move ENV AMT above neutral 80 and shorten DECAY for a pluck. Increase RES cautiously and compare at a matched output level. To hear pitch LFO, both LFO DEP and the panel PITCH MOD route must be nonzero; GLIDE remains in CONFIG.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.



## Model reference

PULSELINE 101 is the first complete analogue-style subtractive synth. Its internal
identity is PULSELINE (model wire ID 19), category ANALOG, type SUBTRACTIVE. It is
first in the Synths model picker and occupies S1 when that ID is free. Creating a
module allocates one voice; Stretch grants more cells within the existing budget.
Chop copies the entire patch, configuration and numbered presets by value.

Synth-specific definitions and DSP live in
`src/core/audio/Synth/pulseline101`. The existing OscillatorSynth host retains
prepared-bank ownership, tracker parameter commands, VoicePool
allocation and output mixing. It does not create a second sequencer or allocator.

## Editing

The authored panel occupies 48 by 24 twelve-pixel cells (576 by 288 pixels),
centered beneath GAIN, PAN, DRY and SB1-SB4. Its Programmer PA1-PD4 regions bind
fifteen toolkit vertical sliders and a compact 2 by 2 LFO-rate potentiometer.
TV provides the aligned hex-value row, offset downward by half a cell (6 pixels). Left/right follows the artwork's physical
control positions; A+D-pad edits, and L/R switches output focus. The original
matrix view remains the fallback if optional artwork cannot be loaded.
Only sixteen primary parameters are exposed. PULSELINE uses its own
library-based ADSR/LFO and configuration menu; there is no shared modulation
editor or shortcut on this page. Obsolete shared routing fields are ignored
and retained only for file compatibility.

The grid contains these byte-valued panel controls:

| Group | Controls |
|---|---|
| Oscillator | 01 SAW, 02 PULSE, 03 SUB, 04 NOISE |
| Filter | 05 CUTOFF, 06 RES, 07 ENV AMT, 08 KEY TRK |
| Envelope | 09 ATTACK, 0A DECAY, 0B SUSTAIN, 0C RELEASE |
| Performance | 0D PULSE W, 0E LFO RATE, 0F LFO DEP, 10 PITCH MOD |

D-pad selects; A+D-pad edits, double A restores the default. Mouse/touch use the
same Toolkit sliders. Y → CONFIG opens range, sub division, PWM source, LFO shape,
three destination enables and independent trims, VCA mode, note mode, glide mode,
filter, quality and glide time. PITCH MOD on the panel edits the same pitch
route settings shown in CONFIG; they are not independent copies.
Y → CONFIG → FACTORY PRESETS loads INIT, RUBBER BASS, ACID RUN, ROUND SUB,
PULSE LEAD, SLOW SWEEP, LASER, RESO KICK or 1982 SEQUENCE. Creation also installs
these in numbered slots 00–08 for existing PRE playback commands.

Legacy destination wire IDs 29–44 remain reserved for compatibility.
Tracker V1–VF still address the
first fifteen primary parameters. The last panel slot now edits the existing
LFO PITCH enable / PITCH TRIM configuration as PITCH MOD (00 disables the route;
01-FF enables it and sets its depth). LFO DEP remains the master amount, so it
must be nonzero to hear pitch modulation; maximum depth is +/-12 semitones when
both controls are FF. Reset disables pitch modulation. Copy/paste, mutation and
undo operate on the displayed pitch route without changing glide.

GLIDE TIME is available in CONFIG, with GLIDE MODE controlling its activation.
Stored override 16, the existing tracker matrix address for Glide, and destination
wire IDs retain their original meanings. This is a panel binding change, not a
preset or tracker schema migration; old patches retain their sound.
ENV AMT byte 80 is exactly zero. Table pitch/gain/pan, velocity and output sends
are unaffected. No shared modulation framework or preset schema was removed.

Muted sources skip waveform lookup/noise generation once their smoothed level
reaches zero. Master phase, sub division and noise time continue advancing;
unmuting fades in without restarting them. The filter keeps running for tails
and self-oscillation.

Source mixing is additive: each full-level source enters the filter at unity,
with no division by the number of inputs. Combining sources increases filter
drive and can change its saturation. Existing patches therefore play louder.
Output GAIN remains a 0–255 control: 0 is mute, 64 is approximately −6 dB,
128 is unity, 192 is approximately +6 dB and 255 is approximately +12 dB.
Above unity, the curve advances evenly in dB. Boost is applied by the existing
smoothed output stage after the filter/VCA and before the dry/send split.
Old saved levels retain their exact amplitude, although their displayed control
value changes to the new scale. See CTP/CTL v34 (repository reference: `file-formats/project-v34.md`).

## Sound and runtime

A single Phase32 accumulator drives saw and variable pulse. Master wrap counts
divide that phase by two or four for the sub; it cannot drift against the VCO.
Normal and HQ use the shared band-limited waveform-bank levels with interpolation;
Eco uses the raw table and may alias. PWM is the difference of two saw reads and
is bounded to 5–95%. Noise uses the existing deterministic random utility.

The shared ADSR drives the amplifier, bipolar filter modulation and optional PWM.
Cutoff modulation accumulates in log-frequency space before Nyquist limiting.
The shared filter smooths cutoff/resonance; source levels, PWM and output gain use
the shared Slew utility. Modulation and pitch updates run every 32 samples; the
master phase, filter, envelope and amplifier advance at audio rate. Portamento
changes increments without resetting phase. Its 0–5 second setting is a slew
time constant. On remembers the last mono pitch across detached notes; Auto
requires overlapping gates. Pool/backend resets invalidate that pitch memory.
A short gain ramp prevents gate switching discontinuities.

SH STYLE uses the existing nonlinear four-pole ladder with an opt-in feedback
ceiling of 4.3, permitting self-oscillation. LADDER retains its original 3.8 ceiling.
ACID and SVF use the existing processors. This is a musical SH-101-inspired
approximation, not a transistor-level circuit model or a hardware-fidelity claim.
No oversampling is enabled by default.

The mono held-note stack is fixed-capacity, keyed by track and pitch. The newest
held note wins. Tracker OFF releases that track's keys and restores the previous
held track when present; CUT removes its held keys immediately. Ordinary OFF
keeps envelope tails. Retrigger restarts attack from the current envelope level;
Legato preserves the envelope for overlapping notes. A same-sample tracker
replacement counts as overlap. Stolen voices reset all DSP and held-note state.
Table pitch/gain/pan and tracker pitch/gain/pan use the existing host path.

DSP state is preallocated per shared slot. The prepared bank is created outside
playback. Gate, quantized envelope and LFO telemetry fit the spare byte of the
existing 32-bit SynthActivity publication; no locks or extra publication stream
are added. UI waveform, filter and ADSR sketches are analytic previews, not
measured audio traces. Activity markers use actual published voice state.

## Development filter comparison

The optional ORIGINAL/LITE build selection and offline benchmark are documented
in the filter audit (repository reference: `filter-lite.md`) and desktop results (repository reference: `filter-lite-results.md`).
ORIGINAL remains the default; saved presets and primary parameter addresses are unchanged.

The shared preview API and source spectrum are described in Synth visuals (repository reference: `synth-visuals.md`).

## Authored PulseLine panel

`Asset/Glyphs/Synths/PulseLine101.ctg` is an imported copy of the user's artwork.
Its only composition change is the relative bank path, pointing to the preserved
working-bank snapshot in `PulseLine101/Default_12.ctb`. The runtime default bank
and original Glyph Editor files are unchanged. The `.ctg.text` companion stays
with the artwork for label editing; the labels render from their existing CTG
cells and linked CTB masks, not from a second text compositor.

`render/PulseLinePanel` loads and validates the named Programmer regions once,
retains the bank/atlas and uses the shared GlyphRenderer. The scene owns retained
Toolkit bindings and modal lifecycle; SynthEditor owns spatial navigation using
portable coordinate data. Missing assets, masks or required regions fall back to
the existing matrix view and produce a startup diagnostic. No per-frame file I/O
or preset copies are added. Other synth layouts keep their existing controls.

The four display regions contain parameter/voice-state previews, not measured audio:

- WAVE shows a fixed 8 ms processed preview: source mix and PWM feed a separate
  instance of the existing filter DSP, then envelope/gate amplification and synth
  output gain. Played MIDI pitch, oscillator range and quantized LFO pitch depth
  change the period. No automatic amplitude normalization hides gain changes.
  The last matching published voice supplies pitch and envelope/LFO state; idle
  previews use a held C5 and sustain level. Velocity, glide interpolation, tracker
  pitch bends and band-limited oscillator reconstruction are not captured.
- FILTER shows cutoff and a resonance peak, with envelope/LFO movement and
  keyboard tracking from the same published voice pitch (C5 while idle).
- ADSR shows its parameter-defined shape, with a live envelope-level dot.
- LFO shows the configured waveform and depth; rate controls the illustrated
  cycle count (clamped for readability) and animation speed. Its live level dot
  and gate lamp use published voice telemetry. Preview animation is not a
  sample-synchronized audio scope.

The renderer has no audio-thread access and introduces no telemetry schema change.
Scene render tests exercise the imported assets, physical navigation, pitch-mod
binding, CONFIG glide access, and switching back to other synth models.

All four visualiser interiors use textPrimary (normal text colour), with
textInverse traces. The processed waveform uses a preallocated UI-only filter,
1024 warm-up samples and 384 displayed samples at 48 kHz. Results are cached by
source/filter/pitch/amplitude inputs; animation time alone does not rebuild it.
No audio-thread state, allocation or synchronization is added. This is still a
modelled preview, not a captured output scope or a polyphonic mix measurement.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/pulseline101.md`
- `src/core/audio/Synth/pulseline101/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
