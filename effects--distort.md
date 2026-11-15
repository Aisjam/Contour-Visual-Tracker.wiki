# Distort

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A fully processed saturation return.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **DISTORT** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| ALGO | Named saturation modes | Selects the shared saturation kernel. |
| DRIVE | 0–36 dB in 0.5 dB steps | Input drive into the nonlinear processor. |
| TONE | 0–100% | Brightness shaping. |
| OUTPUT | −24 to +12 dB in 0.5 dB steps | Return level after drive. |

## First exercise

Begin at Soft Clip, 6 dB drive, full Tone and 0 dB Output. Raise the instrument send to drive the bus, then lower OUTPUT for a fair loudness comparison. Up/Down changes the gain fields by 8 dB.

## Signal and lifecycle

There is no separate bus dry/mix parameter. 8BIT uses eight bits; CRUNCH uses six bits and a four-sample hold. Other modes share Master Saturation kernels. Nonlinear stages are not oversampled and may alias.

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
