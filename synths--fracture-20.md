# FRACTURE-20

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 21 (decimal).** Create it in Synths with A on an empty cell, choose **FRACTURE-20**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Create a new patch or recall CLASSIC for the revised panel. Choose SAW and SQUARE, set MIX near the middle, then lower LP CUT while keeping HP CUT low enough to retain bass. Add ENV AMT above neutral and use a short DECAY. Select PWM on one oscillator and raise LFO DEP to hear its linked cutoff/PWM movement. Old loaded presets may show the legacy panel instead.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.



## Model reference


Newly created instruments and CLASSIC/EXTENDED factory resets use this panel.
Hold A and use the D-pad to edit; the tracker matrix follows the same row order.

| | A | B | C | D |
|---|---|---|---|---|
| P1 | WAV1 | WAV2 | MIX | TUNE |
| P2 | LP CUT | LP RES | HP CUT | HP RES |
| P3 | ATTACK | DECAY | SUSTAIN | ENV AMT |
| P4 | LFO RATE | LFO DEP | DRIVE | FDBK |

Both waveform selectors offer SAW / SQUARE / PULSE / PWM / NOISE.
Square is 50% duty, Pulse is fixed 12.5% duty, and PWM moves around 50% by
up to +/-45 percentage points. Each oscillator selects independently.
No routing selection or secondary configuration is required.

The shared retriggered triangle LFO automatically moves LP cutoff and any selected
PWM oscillator. LFO DEP is unipolar, 0..100%; zero stops both movements.
LFO RATE selects a period in beats: 1/16, 1/8, 1/4, 1/2, 1, 2, 4, 8, 16, 32.
LP depth is up to 4.961 octaves. PWM uses that same depth as a 0..45% duty excursion.

ATTACK/DECAY control the LP envelope in centiseconds (0..2.55 seconds);
SUSTAIN is 0..100%; ENV AMT is bipolar (-5..+4.961 octaves), neutral at 128.
Filter envelope release is fixed at 160 ms. VCA attack/release remain the saved
preset gate times; the amplitude gate is independent of the filter envelope.
HP CUT and HP RES are static unless edited or controlled by tracker P2C/P2D.
LP/HP cutoff, tuning and feedback retain their mappings. DRIVE now displays the
post-VCA Safety Valve macro in percent; see valve/OTA revision (repository reference: `safety-valve.md`).

Older CTS/CTP/CTL presets keep the original panel, waveform lists, modulation
and tracker meanings. This is deliberate compatibility, not a routing option.
Factory reset replaces that patch with the new panel. The ten authored legacy
presets retain their original layout; the valve/OTA revision deliberately changes their sound. See format contract (repository reference: `file-formats/project-v41.md`) and
MS-20 filter review (repository reference: `fracture-comparison.md`).

The earlier implementation report below describes the original control layout.
Its historical validation does not certify the new revision.


## Compatibility

Older presets can retain the original HPF/LPF/HENV/LENV panel. Factory reset adopts the new panel. Do not transfer numeric instructions from the new layout to an old preset without checking its displayed labels.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/fracture.md`
- `src/core/audio/Synth/fracture/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
