# Reverb

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A shared stereo reverberant space.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **REVERB** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| ROOM | 0–100 | Size/decay character of the reverberant space. |
| DAMP | 0–100 | High-frequency damping. |
| WIDTH | 0–100 | Stereo width of the return. |
| MIX | 0–100 | Wet-return contribution; DRY remains at the instrument. |

## First exercise

Start with a short melodic phrase, moderate ROOM and low send. Increase ROOM for a longer space, then DAMP to darken the tail. Muting the lane stops new input but does not erase an existing shared tail.

## Signal and lifecycle

Uses the existing Freeverb implementation. The shared return is not attributed back to an individual track; multiple senders share its state.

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
