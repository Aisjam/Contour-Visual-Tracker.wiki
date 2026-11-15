# Filter

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A shared state-variable filter return.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **FILTER** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| MODE | LP / HP / BP / NOTCH | Selects the filter output. |
| CUTOFF | 20–20000 Hz, logarithmic | Frequency, capped at 45% of device sample rate. |
| RESONANCE | 0–100 | Emphasis near cutoff with bounded damping. |
| DRIVE | 0–100 | Input drive. |

## First exercise

Choose LP and start with a low send. Sweep cutoff down while comparing the unchanged dry signal. For a fully filtered sound, lower DRY intentionally; the effect bus does not remove the independent dry path.

## Signal and lifecycle

Tuning, damping and input drive are smoothed. Mode outputs crossfade without resetting history.

The bus is shared by every source sending into it. MASTER returns wet output to the master; NEXT forwards it to the following bus; BOTH does both. SB4 is always MASTER. OFF/bypass retains settings and stops accepting new input; existing tails may continue. Saved parameters do not preserve live delay/loop histories. Multiple full-level returns can increase the summed level.

[Master processing](effects--master) · [Routing and temporary performance sends](effects--routing)

## What should be here

| Documentation still to add |
| --- |
| A labelled effect panel, a matched-level dry/wet audio example and a small downloadable preset. |

## Evidence and verification

Repository sources used for this page:

- `docs/effects.md`
- `docs/effects-library.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.
